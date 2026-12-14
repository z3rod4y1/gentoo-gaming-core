# 🎮 gaming.config — кастомный конфиг ядра Linux для игрового ПК

> **Версия:** и ядро, и этот конфиг — **6.18.63-gentoo** (Gentoo Linux). На других версиях ядра часть символов может называться иначе или отсутствовать.

Фрагмент конфигурации ядра, собранный под конкретное железо и протестированный в видео (ссылка: [YouTube](https://youtu.be/KpkBxo68Agg)).

| Компонент | Модель |
|---|---|
| CPU | AMD Ryzen 5 5600X (Zen 3, 6C/12T) |
| GPU | AMD Radeon RX 5700 XT (Navi 10, RDNA 1) |
| RAM | 32 ГБ |
| Накопитель | NVMe SSD |
| Периферия | DualSense (PS5), Xbox/Nintendo-геймпады, рули |

**Цели:** низкие задержки, плавный frametime в играх через Proton/Wine, корректная работа геймпадов, датчиков (MangoHud) и GameMode.

## 📑 Оглавление

- [Предупреждения](#warnings)
- [Как скачать конфиг](#download)
- [Инструкция по сборке](#build)
- [Справочник параметров](#params)
- [Параметры запуска Steam](#steam)
- [make.conf для Gentoo](#makeconf)

---

<a id="warnings"></a>

## ⚠️ Предупреждения — прочитайте до сборки

1. **Это не полный `.config`, а фрагмент (fragment).** Нельзя просто скопировать его как `.config` — ядро не загрузится или соберётся с настройками по умолчанию. Применяйте его через `scripts/kconfig/merge_config.sh` поверх рабочего конфига дистрибутива (см. инструкцию ниже).
2. **Конфиг подогнан под моё железо.** На другом CPU/GPU/материнской плате часть параметров бесполезна, а часть (например, датчик `NCT6775`) не заработает.
3. **Сначала проверьте, что на вашей системе остаётся запасное ядро.** Никогда не удаляйте штатное ядро дистрибутива. Если новое не загрузится — выберите старое в меню GRUB/systemd-boot.
4. **Secure Boot.** Самосборное ядро не подписано. Либо отключите Secure Boot, либо подпишите ядро и модули своим ключом (MOK / `sbctl`).
5. **`NTSYNC` требует ядро 6.14 или новее**, а в Proton/Wine — версию с поддержкой ntsync. На более старых ядрах параметр не появится.
6. **Проприетарные/DKMS-модули** (NVIDIA, VirtualBox, ZFS и т. п.) придётся пересобирать под ваше ядро. Для видеокарт AMD это не нужно (драйвер `amdgpu` — в ядре).
7. **Прошивки (firmware) обязательны.** Для видеокарты AMD нужен пакет `linux-firmware`, иначе при загрузке будет чёрный экран или программный рендеринг. Если `amdgpu` собран модулем (`=m`), прошивки берутся из initramfs.
8. **Отключённая отладка (`DEBUG_KERNEL`, `FTRACE`)** может сломать профилирование, `perf`, часть eBPF-инструментов и BTF (нужен, например, для sched_ext и некоторых утилит). Отключение `DEBUG_KERNEL` также скрывает выбор вида отладочной информации, поэтому она не собирается. Ускорение от этого на практике минимально — это скорее экономия размера ядра.
9. **BBR** улучшает пропускную способность, но может вести себя агрессивнее к другим потокам в сети. Эффект на пинг в играх не гарантирован.
10. **`-march=native` (флаг сборки `KCFLAGS`).** Ядро собирается с инструкциями именно вашего процессора. Такое ядро и его модули **нельзя** переносить на другой процессор, на старые CPU или в виртуальную машину с урезанным набором инструкций: возможна ошибка «invalid opcode» или зависание при загрузке. Собирайте ядро на том же ПК, где будете его запускать, и после замены процессора пересоберите. Сборка внешних модулей должна идти с теми же флагами. Флаг передаётся в команде `make` и в `gaming.config` не прописан. Выигрыш обычно небольшой и зависит от нагрузки.
11. **Вы собираете ядро на свой риск.** Автор не несёт ответственности за потерю данных. Сделайте бэкап до экспериментов.

### 📦 Что внутри

Файл `gaming.config` (ядро **6.18.63-gentoo**) состоит из следующих блоков:

| Блок | Что настраивает | Ключевые параметры |
|---|---|---|
| Процессор | Многоядерность и топология процессора | `SMP`, `SCHED_MC`, `SCHED_SMT`, `CPU_SUP_AMD`, `AMD_NB`, `NR_CPUS=16` |
| Частоты | Драйвер `amd-pstate` в active-режиме и governors | `X86_AMD_PSTATE`, `DEFAULT_MODE=3`, `CPU_FREQ_GOV_*` |
| Задержки | Вытеснение и частота таймера | `PREEMPT`, `PREEMPT_DYNAMIC`, `HZ_1000`, `NO_HZ_FULL` |
| Видеокарта и Proton | Драйвер видеокарты AMD, вычисления, синхронизация Wine | `DRM_AMDGPU`, `DRM_AMD_DC`, `HSA_AMD`, `DRM_AMDGPU_USERPTR`, `NTSYNC` |
| Память и NVMe | Большие страницы, zram, MGLRU, драйвер SSD | `TRANSPARENT_HUGEPAGE_MADVISE`, `ZRAM`, `ZRAM_BACKEND_ZSTD`, `LRU_GEN`, `BLK_DEV_NVME` |
| Сеть | BBR и очередь `fq` по умолчанию | `TCP_CONG_BBR`, `DEFAULT_BBR`, `NET_SCH_FQ`, `DEFAULT_FQ` |
| Отладка | Отключена для уменьшения сборки | `DEBUG_KERNEL`, `FTRACE` |
| Геймпады и периферия | DualSense, Xbox, Switch, виртуальный ввод | `HID_PLAYSTATION`, `JOYSTICK_XPAD`, `HID_NINTENDO`, `UHID`, `INPUT_UINPUT` |
| Мониторинг | Датчики для MangoHud | `HWMON`, `SENSORS_K10TEMP`, `SENSORS_NCT6775`, `PERF_EVENTS_AMD_*` |
| Звук | Таймер и MIDI для PipeWire/ALSA | `SND_HRTIMER`, `SND_SEQUENCER` |
| GameMode и ввод-вывод | cgroups и планировщик BFQ | `BLK_CGROUP`, `BLK_DEV_THROTTLING`, `IOSCHED_BFQ` |

Подробное описание каждого параметра — в разделе «Справочник параметров» ниже.

Что остаётся на вашей стороне:
- `CONFIG_SENSORS_NCT6775` нужен только на платах с чипом Nuvoton. Проверьте через `sensors-detect`; для чипов ITE нужен `CONFIG_SENSORS_IT87`.
- Без `DEBUG_INFO_BTF` не заработают eBPF-инструменты, которым нужен BTF, и sched_ext.
- В active-режиме `amd-pstate` используются только governors `performance` и `powersave`; `schedutil` остаётся запасным вариантом.

---

<a id="download"></a>

## ⬇️ Как скачать конфиг

Замените `USER` и `REPO` на имя аккаунта и репозитория:

```bash
wget https://raw.githubusercontent.com/USER/REPO/main/gaming.config
# или
curl -LO https://raw.githubusercontent.com/USER/REPO/main/gaming.config
```

---

<a id="build"></a>

## 🛠 Полная инструкция по сборке

Ниже — путь для Debian/Ubuntu, затем команды для Arch и Fedora. Сборка занимает от ~10 до ~30 минут и более, в зависимости от процессора.

### 🐧 Вариант для Gentoo (6.18.63-gentoo)

```bash
sudo emerge --ask sys-kernel/gentoo-sources:6.18.63 sys-kernel/linux-firmware sys-kernel/dracut
sudo eselect kernel list && sudo eselect kernel set linux-6.18.63-gentoo
cd /usr/src/linux
sudo cp /proc/config.gz /tmp/ && zcat /tmp/config.gz | sudo tee .config >/dev/null   # или .config от sys-kernel/gentoo-kernel
sudo scripts/kconfig/merge_config.sh .config ~/gaming.config
sudo make olddefconfig
sudo make -j$(nproc) KCFLAGS="-march=native"
sudo make modules_install
sudo make install
sudo dracut --force --kver 6.18.63-gentoo
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Если `/proc/config.gz` недоступен, возьмите конфиг из `sys-kernel/gentoo-kernel` или сделайте `make defconfig` и доработайте его через `make menuconfig`. Модули вне дерева (если есть) пересоберите: `sudo emerge @module-rebuild`.

### 1. Зависимости (общий вариант)

**Debian / Ubuntu:**
```bash
sudo apt update
sudo apt install build-essential bc bison flex libssl-dev libelf-dev libncurses-dev \
  dwarves zstd cpio rsync kmod initramfs-tools wget git linux-firmware
```

**Arch:**
```bash
sudo pacman -S --needed base-devel bc cpio pahole libelf ncurses zstd xz git linux-firmware
```

**Fedora:**
```bash
sudo dnf install @development-tools bc bison flex openssl-devel elfutils-libelf-devel \
  ncurses-devel dwarves zstd cpio rsync perl linux-firmware
```

### 2. Исходники ядра

Берите свежий stable с [kernel.org](https://www.kernel.org/):
```bash
mkdir -p ~/kernel && cd ~/kernel
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.X.Y.tar.xz   # подставьте актуальную версию
tar xf linux-6.X.Y.tar.xz && cd linux-6.X.Y
```
Для `NTSYNC` версия должна быть **6.14+**; конфиг проверялся для 6.18.63-gentoo.

### 3. Базовый конфиг + мой фрагмент

```bash
cp /boot/config-$(uname -r) .config            # рабочий конфиг вашего дистрибутива
cp ~/gaming.config ./gaming.config
scripts/kconfig/merge_config.sh .config gaming.config   # без -m: скрипт сам сверит результат
make olddefconfig                               # доустановит остальные символы по умолчанию
```
На Arch базовый конфиг: `zcat /proc/config.gz > .config`.

### 4. Проверка, что параметры применились

```bash
for o in PREEMPT_DYNAMIC HZ_1000 X86_AMD_PSTATE NTSYNC LRU_GEN TCP_CONG_BBR DRM_AMDGPU; do
  grep -E "^CONFIG_$o[= ]" .config || echo "!! CONFIG_$o НЕ ВКЛЮЧЁН"
done
```
Скрипт `merge_config.sh` печатает «Value requested for … not in final .config» только когда запущен **без** ключа `-m`: с `-m` он лишь объединяет файлы и ничего не сверяет. Поэтому после `make olddefconfig` проверьте конфиг сами:
```bash
grep -E '^(CONFIG_|# CONFIG_)' gaming.config | while read -r l; do grep -qxF "$l" .config || echo "НЕ ПРИМЕНЕНО: $l"; done
```
Если какой-то параметр пропал — он либо зависит от другого, либо не существует в вашей версии. Посмотрите через `make menuconfig` (клавиша `/` — поиск символа).

### 5. (Опционально) Уменьшить сборку

Чтобы собирать только нужные модули:
```bash
make localmodconfig
```
⚠️ Перед этим подключите все устройства (геймпады, USB-накопители, Bluetooth), иначе их драйверы не попадут в сборку. Я рекомендую пропустить этот шаг при первой сборке.

Для удобства уберите подпись и ключи дистрибутива, если сборка падает на сертификатах:
```bash
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str LOCALVERSION "-gaming"
```

### 6. Сборка

```bash
make -j$(nproc)
```
Флаг `-march=native` передаётся через `KCFLAGS`, поэтому в `make` он указывается явно:
```bash
make -j$(nproc) KCFLAGS="-march=native"
```
Вместо `native` можно указать конкретную архитектуру вашего CPU, например `-march=znver3` для Zen 3 или `-march=skylake` для Intel Skylake. Проверить, что флаг применился: `make V=1 KCFLAGS="-march=native" | grep -m1 march`.

### 7. Установка

```bash
sudo make modules_install
sudo make install
```

- **Debian/Ubuntu:** `make install` сам создаёт initramfs и обновляет GRUB.
- **Fedora:** `make install` вызывает `kernel-install`, initramfs создаст dracut.
- **Arch:** вручную:
```bash
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-linux-gaming
sudo mkinitcpio -k $(make -s kernelrelease) -g /boot/initramfs-linux-gaming.img
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
Если у вас Debian/Ubuntu и initramfs не создан:
```bash
sudo update-initramfs -c -k $(make -s kernelrelease)
sudo update-grub
```

Альтернатива для Debian/Ubuntu — собрать .deb-пакет, который легко удалить:
```bash
make -j$(nproc) KCFLAGS="-march=native" bindeb-pkg
sudo dpkg -i ../linux-image-*-gaming*.deb
```

### 8. Загрузка и проверка

```bash
sudo reboot
# в меню загрузчика выберите новое ядро (Advanced options)
uname -r
cat /sys/devices/system/cpu/amd_pstate/status       # ожидается: active
cat /sys/kernel/mm/transparent_hugepage/enabled      # [madvise]
sysctl net.ipv4.tcp_congestion_control               # bbr
cat /sys/kernel/mm/lru_gen/enabled                   # 0x0007
ls /dev/ntsync                                       # есть при ядре 6.14+ и загруженном модуле
sensors                                              # k10temp, amdgpu
```

### 9. Доводка после установки

Если `fq` и BBR не стали значениями по умолчанию, включите их вручную:
```bash
echo -e "net.core.default_qdisc=fq\nnet.ipv4.tcp_congestion_control=bbr" | sudo tee /etc/sysctl.d/99-gaming.conf
sudo sysctl --system
```

Автозагрузка модуля ntsync и датчиков:
```bash
echo -e "ntsync\nnct6775" | sudo tee /etc/modules-load.d/gaming.conf
```

Планировщик ввода-вывода для NVMe (обычно `none` лучше всего, BFQ — для HDD/SATA):
```bash
echo 'ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/scheduler}="none"' | sudo tee /etc/udev/rules.d/60-ioschedulers.rules
```

### 10. Откат и удаление

```bash
sudo rm /boot/vmlinuz-6.X.Y-gaming /boot/initramfs-6.X.Y-gaming.img /boot/System.map-6.X.Y-gaming
sudo rm -r /lib/modules/6.X.Y-gaming
sudo update-grub   # или grub-mkconfig
```

---

<a id="params"></a>

## 📖 Справочник параметров

### Процессор (Ryzen 5 5600X / Zen 3)

| Параметр | За что отвечает |
|---|---|
| `CONFIG_SMP` | Поддержка многоядерных процессоров. |
| `CONFIG_SCHED_MC` | Планировщик учитывает многоядерную топологию (общий кэш L3), чтобы потоки одной игры оставались рядом. |
| `CONFIG_SCHED_SMT` | Учёт SMT (Hyper-Threading у AMD): планировщик знает, что у ядра 2 логических потока. |
| `CONFIG_X86_AMD_PSTATE` | Современный драйвер частот AMD с аппаратным управлением через CPPC. Быстрее реагирует на нагрузку, чем `acpi-cpufreq`. |
| `CONFIG_X86_AMD_PSTATE_DEFAULT_MODE=3` | Режим по умолчанию: 1 — отключён, 2 — passive, 3 — active (EPP), 4 — guided (в новых ядрах). Здесь выбран active. |
| `CONFIG_CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` | Governor по умолчанию — `schedutil`, управляется планировщиком. Работает в passive/guided-режимах. |
| `CONFIG_NR_CPUS=16` | Максимум логических CPU. У 5600X их 12; меньшее значение экономит память ядра. |

### Задержки и отзывчивость

| Параметр | За что отвечает |
|---|---|
| `CONFIG_PREEMPT` | Полное вытеснение: ядро можно прервать почти везде. Снижает задержки ценой небольшого падения пропускной способности. |
| `CONFIG_PREEMPT_DYNAMIC` | Позволяет менять модель вытеснения параметром загрузки `preempt=none/voluntary/full`. |
| `CONFIG_HZ_1000` / `CONFIG_HZ=1000` | Частота системного таймера 1000 Гц: точнее тайминги, чуть выше нагрузка и энергопотребление. |
| `CONFIG_NO_HZ_FULL` | Режим без периодического таймерного тика для выделенных ядер, задаются параметром `nohz_full=`. |

### Видеокарта (RX 5700 XT) и Proton

| Параметр | За что отвечает |
|---|---|
| `CONFIG_DRM_AMDGPU=m` | Основной драйвер AMD GPU (модулем, грузится из initramfs). |
| `CONFIG_DRM_AMD_DC` | Display Core — современный стек вывода изображения (HDMI/DP, FreeSync, мультимонитор). Обязателен. |
| `CONFIG_DRM_AMD_DC_FP` | Поддержка плавающей точки в DC, нужна для современных GPU (включается автоматически). |
| `CONFIG_HSA_AMD` | Подсистема KFD для вычислений (ROCm/OpenCL). |
| `CONFIG_DRM_AMDGPU_USERPTR` | Всегда включает поддержку записи в userptr-память (память приложения, отображаемая в GPU; нужна для compute/HSA). |
| `CONFIG_NTSYNC` | Драйвер `/dev/ntsync`: эмулирует примитивы синхронизации Windows NT в ядре. Ускоряет многопоточные игры в Wine/Proton по сравнению с esync/fsync. Нужно ядро 6.14+. |

### Память и NVMe

| Параметр | За что отвечает |
|---|---|
| `CONFIG_TRANSPARENT_HUGEPAGE` | Прозрачные большие страницы (2 МБ): меньше промахов TLB в играх. |
| `CONFIG_TRANSPARENT_HUGEPAGE_MADVISE` | Большие страницы только для приложений, которые запросили их через `madvise()`. Безопасный режим против фрагментации и лагов. |
| `CONFIG_ZRAM` | Сжатый swap в ОЗУ. |
| `CONFIG_ZRAM_DEF_COMP_ZSTD` | Алгоритм сжатия zram по умолчанию — zstd (хорошее сжатие при приемлемой скорости). |
| `CONFIG_ZSTD_COMPRESS` | Библиотека сжатия zstd в ядре. |
| `CONFIG_BLK_DEV_NVME` | Драйвер NVMe SSD (собран в ядро, чтобы корень находился без initramfs-модулей). |
| `CONFIG_ZRAM_BACKEND_ZSTD` | Бэкенд zstd для zram (нужен для выбора zstd по умолчанию). |
| `CONFIG_LRU_GEN` | MGLRU — многопоколенный LRU. Лучше выбирает, какие страницы выгружать при нехватке памяти. |
| `CONFIG_LRU_GEN_ENABLED` | Включает MGLRU по умолчанию. |

### Сеть

| Параметр | За что отвечает |
|---|---|
| `CONFIG_TCP_CONG_ADVANCED` | Открывает выбор алгоритмов контроля перегрузки TCP. |
| `CONFIG_TCP_CONG_BBR` | Алгоритм BBR от Google: ориентируется на пропускную способность и RTT, а не на потери пакетов. |
| `CONFIG_DEFAULT_BBR` | Делает BBR алгоритмом по умолчанию. |
| `CONFIG_NET_SCH_FQ` | Планировщик очереди Fair Queue — рекомендуется в паре с BBR. |
| `CONFIG_NET_SCH_DEFAULT` / `CONFIG_DEFAULT_FQ` | Делают `fq` qdisc по умолчанию. |

### Отладка (отключена)

| Параметр | За что отвечает |
|---|---|
| `# CONFIG_DEBUG_KERNEL is not set` | Выключает группу отладочных опций ядра. Выбор вида отладочной информации (`DEBUG_INFO_*`) доступен только при включённом `DEBUG_KERNEL`, поэтому при его отключении отладочные символы не добавляются: меньше размер сборки и время компиляции. |
| `# CONFIG_FTRACE is not set` | Трассировка ядра. Отключение убирает накладные расходы, но лишает инструментов `trace-cmd`/`perf trace`. |

### CPU: дополнительно

| Параметр | За что отвечает |
|---|---|
| `CONFIG_CPU_SUP_AMD` | Поддержка особенностей процессоров AMD. |
| `CONFIG_PERF_EVENTS_AMD_POWER` | Счётчики энергопотребления AMD в `perf`. |
| `CONFIG_PERF_EVENTS_AMD_UNCORE` | Счётчики производительности uncore-частей (L3, Data Fabric) в `perf`. |
| `CONFIG_AMD_NB` | Доступ к северному мосту AMD (используется драйверами температуры и др.). |

### Геймпады и периферия

| Параметр | За что отвечает |
|---|---|
| `CONFIG_UHID` | Создание виртуальных HID-устройств из userspace (нужно Steam Input, Bluetooth-стеку). |
| `CONFIG_INPUT_UINPUT` | Виртуальные устройства ввода (Steam Input, ремапперы, эмуляторы клавиатуры/геймпада). |
| `CONFIG_INPUT_EVDEV` | Интерфейс `/dev/input/event*` — основа ввода в Linux. |
| `CONFIG_INPUT_JOYDEV` | Старый джойстик-интерфейс `/dev/input/js*`. |
| `CONFIG_HID_PLAYSTATION` | Драйвер DualSense/DualShock 4: тачпад, гироскоп, адаптивные триггеры, LED. |
| `CONFIG_PLAYSTATION_FF` | Вибрация (force feedback) для геймпадов PlayStation. |
| `CONFIG_HID_SONY` | Старые устройства Sony (DualShock 3, PS-пульты, часть клавиатур). |
| `CONFIG_SONY_FF` | Вибрация для устройств Sony. |
| `CONFIG_HID_MICROSOFT` | Устройства Microsoft по HID, в том числе Xbox-геймпады по Bluetooth. |
| `CONFIG_MICROSOFT_FF` | Вибрация для устройств Microsoft. |
| `CONFIG_JOYSTICK_XPAD` | Драйвер проводных Xbox-геймпадов (360/One/Series). `_FF` — вибрация, `_LEDS` — индикатор. |
| `CONFIG_HID_NINTENDO` | Switch Pro Controller и Joy-Con. |
| `CONFIG_NINTENDO_FF` | Вибрация для геймпадов Nintendo. |
| `CONFIG_LEDS_CLASS_MULTICOLOR` | Управление многоцветными светодиодами (подсветка DualSense). |

### Мониторинг (MangoHud)

| Параметр | За что отвечает |
|---|---|
| `CONFIG_HWMON` | Основа подсистемы аппаратного мониторинга. |
| `CONFIG_SENSORS_K10TEMP` | Температура процессоров AMD (Tctl/Tdie). |
| `CONFIG_SENSORS_NCT6775` | Датчики чипов Nuvoton на материнской плате (вентиляторы, напряжения). |
| `CONFIG_PERF_EVENTS_AMD_POWER` / `_UNCORE` | См. раздел «CPU: дополнительно». |

### Звук (PipeWire)

| Параметр | За что отвечает |
|---|---|
| `CONFIG_SND_HRTIMER` | Высокоточный таймер для ALSA — более ровная подача звука. |
| `CONFIG_SND_SEQUENCER` | MIDI-секвенсор ALSA, нужен части звуковых приложений. |

### GameMode, частоты и ввод-вывод

| Параметр | За что отвечает |
|---|---|
| `CONFIG_CPU_FREQ_GOV_PERFORMANCE` | Governor «максимальная частота». GameMode переключает на него во время игры. |
| `CONFIG_CPU_FREQ_GOV_POWERSAVE` | Governor «экономия» (в active-режиме amd-pstate определяет работу через EPP). |
| `CONFIG_CPU_FREQ_GOV_SCHEDUTIL` | Governor, управляемый планировщиком. |
| `CONFIG_BLK_CGROUP` | Управление блочным вводом-выводом через cgroups. |
| `CONFIG_BLK_DEV_THROTTLING` | Ограничение скорости ввода-вывода для cgroup. |
| `CONFIG_IOSCHED_BFQ` | Планировщик BFQ: справедливое распределение I/O, хорош для HDD и отзывчивости. |
| `CONFIG_BFQ_GROUP_IOSCHED` | Поддержка cgroup в BFQ. |

---

<a id="cmdline"></a>

## 📋 Рекомендуемые параметры командной строки ядра (опционально)

```
amd_pstate=active  preempt=full  transparent_hugepage=madvise
```

<a id="steam"></a>

## 🚀 Параметры запуска Steam

Вставьте строку в Steam → правый клик по игре → **Свойства → Параметры запуска**:

```
VKBASALT_KEY=Home VKBASALT_CONFIG_FILE=/home/binah/.var/app/ru.linux_gaming.PortProton/data/vkBasalt.conf ENABLE_VKBASALT=1 MESA_SHADER_CACHE_MAX_SIZE=12G AMD_VULKAN_ICD=RADV PROTON_NO_NTSYNC=0 gamemoderun %command%
```

| Параметр | За что отвечает |
|---|---|
| `ENABLE_VKBASALT=1` | Включает слой vkBasalt — постобработку Vulkan (резкость CAS, SMAA, шейдеры ReShade и др.). |
| `VKBASALT_CONFIG_FILE=…` | Путь к файлу настроек vkBasalt. В примере файл лежит в данных Flatpak-версии PortProton. **Замените путь (и имя пользователя `binah`) на свой.** |
| `VKBASALT_KEY=Home` | Устаревшая переменная выбора клавиши переключения: в старых версиях vkBasalt она работала, в актуальных не влияет. Сейчас клавиша задаётся в файле настроек параметром `toggleKey` (по умолчанию `Home`) [web:39][web:42]. Строку можно удалить. |
| `MESA_SHADER_CACHE_MAX_SIZE=12G` | Максимальный размер дискового кэша шейдеров Mesa. Больше кэш — реже подлагивания при повторной компиляции шейдеров [web:35]. |
| `AMD_VULKAN_ICD=RADV` | Принудительно использовать драйвер RADV (Mesa) вместо AMDVLK [web:35]. |
| `PROTON_NO_NTSYNC=0` | `1` отключает NTSYNC и возвращает FSync [web:35]. Значение `0` не отключает его, то есть NTSYNC остаётся доступным. Работает при поддержке в ядре (`CONFIG_NTSYNC`, см. справочник) и в вашей сборке Proton. |
| `gamemoderun %command%` | Запускает игру через GameMode (переключает governor CPU, приоритеты ввода-вывода). `%command%` — подстановка Steam для команды запуска игры. |

> Пути и переменные для PortProton/vkBasalt подходят вам, если используете те же программы. Для обычного Proton без vkBasalt оставьте только `MESA_SHADER_CACHE_MAX_SIZE`, `AMD_VULKAN_ICD`, `PROTON_NO_NTSYNC` и `gamemoderun %command%`.

---

<a id="makeconf"></a>

## 🧱 make.conf для Gentoo

Файл `/etc/portage/make.conf`. Значения под число потоков, объём ОЗУ и видеокарту нужно подставить свои.

> ⚠️ `make.conf` управляет сборкой пакетов через Portage. Ядро, собираемое вручную командой `make` в `/usr/src/linux`, эти флаги **не использует**: для него `-march=native` передаётся через `KCFLAGS` (см. инструкцию по сборке).

```bash
# --- Оптимизация компиляции (пример для Zen 3) ---
COMMON_FLAGS="-march=native -O2 -pipe"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
FCFLAGS="${COMMON_FLAGS}"
FFLAGS="${COMMON_FLAGS}"
RUSTFLAGS="-C target-cpu=native -C opt-level=2"

CHOST="x86_64-pc-linux-gnu"

# --- Многопоточность (пример: 12 потоков CPU + 32 ГБ ОЗУ) ---
MAKEOPTS="-j12 -l12"
EMERGE_DEFAULT_OPTS="--jobs=4 --load-average=12 --keep-going --with-bdeps=y --verbose"

# Ускорение работы Portage
FEATURES="parallel-fetch parallel-install candy cgroup"
PORTAGE_NICENESS="15"
PORTAGE_IONICE_COMMAND="ionice -c 3 -p \${PID}"

# --- Сборка в оперативной памяти ---
PORTAGE_TMPDIR="/dev/shm"

# --- Графика, звук и игровые зависимости ---
VIDEO_CARDS="amdgpu radeonsi"
INPUT_DEVICES="libinput"
ALSA_CARDS="hda-intel"
ABI_X86="32 64"

# --- Глобальные USE-флаги для игр и десктопа ---
USE="wayland pipewire sound-server vulkan vaapi vdpau gles2 screencast \
     networkmanager bluetooth dbus udev policykit udisks \
     zstd lz4 lto pgo -bindist"

# --- Локализация ---
L10N="ru en"
LINGUAS="ru en"
LC_MESSAGES=C.UTF-8

# --- Лицензии, архитектура и загрузчик ---
ACCEPT_LICENSE="*"
ACCEPT_KEYWORDS="amd64"
GRUB_PLATFORMS="efi-64"

GENTOO_MIRRORS="https://mirror.yandex.ru/gentoo-distfiles/"
AMDGPU_TARGETS="gfx1010"
```

### Что делает каждый параметр

| Параметр | За что отвечает |
|---|---|
| `COMMON_FLAGS` | Общие флаги компилятора. `-march=native` — инструкции вашего CPU, `-O2` — стандартный уровень оптимизации, `-pipe` — передача данных между этапами компиляции через каналы, а не временные файлы. |
| `CFLAGS`, `CXXFLAGS`, `FCFLAGS`, `FFLAGS` | Флаги для C, C++ и Fortran (два варианта). Здесь берут `COMMON_FLAGS`. |
| `RUSTFLAGS` | Флаги для Rust: `target-cpu=native` — оптимизация под ваш CPU, `opt-level=2` — уровень оптимизации. |
| `CHOST` | Целевая тройка платформы. Начиная с профиля 23.0 Gentoo рекомендует **не указывать** её в `make.conf` [web:33]. |
| `MAKEOPTS="-j12 -l12"` | Параллельные задачи сборки одного пакета (`-j`) и ограничение средней загрузки (`-l`). Ставьте число потоков вашего CPU. |
| `EMERGE_DEFAULT_OPTS` | Параметры `emerge` по умолчанию: `--jobs=4` — до 4 пакетов одновременно, `--load-average=12` — не запускать новые при высокой загрузке, `--keep-going` — продолжать после ошибки одного пакета, `--with-bdeps=y` — учитывать зависимости сборки, `--verbose` — подробный вывод. |
| `FEATURES` | `parallel-fetch` — скачивать параллельно со сборкой, `parallel-install` — параллельная установка, `candy` — индикатор прогресса при расчёте зависимостей [web:40], `cgroup` — запуск сборок в cgroup. |
| `PORTAGE_NICENESS="15"` | Понижает приоритет CPU для сборок, чтобы система оставалась отзывчивой. |
| `PORTAGE_IONICE_COMMAND` | Команда, которая ставит сборкам класс ввода-вывода «idle» (`-c 3`), чтобы они не мешали работе. |
| `PORTAGE_TMPDIR="/dev/shm"` | Сборка в оперативной памяти: быстрее и меньше нагрузки на SSD. Содержимое пропадает при перезагрузке. Тяжёлые пакеты (например, LLVM, Rust, Firefox, Chromium) в RAM не помещаются или занимают слишком много, поэтому для них в отдельном файле конфигурации (`package.env`) `PORTAGE_TMPDIR` переопределён на обычный диск, и они собираются там. |
| `VIDEO_CARDS="amdgpu radeonsi"` | Драйверы: ядерный `amdgpu` и Mesa-драйвер `radeonsi` (OpenGL). Vulkan RADV включает USE-флаг `vulkan`. |
| `INPUT_DEVICES="libinput"` | Драйвер ввода для клавиатуры, мыши и тачпада. |
| `ALSA_CARDS="hda-intel"` | Драйверы звуковых карт ALSA: HD Audio (встроенный звук). |
| `ABI_X86="32 64"` | Собирать библиотеки в 32 и 64 бит (multilib) — нужно для Steam, Wine и старых игр. |
| `USE` | Глобальные USE-флаги: `wayland`, `pipewire`, `sound-server` — графика и звук; `vulkan`, `vaapi`, `vdpau`, `gles2` — графические API и аппаратное видео; `screencast` — захват экрана; `networkmanager`, `bluetooth` — сеть и Bluetooth; `dbus`, `udev`, `policykit`, `udisks` — системные службы и автомонтирование; `zstd`, `lz4` — быстрые алгоритмы сжатия; `lto`, `pgo` — оптимизации при сборке пакетов, которые их поддерживают (сборка дольше); `-bindist` — отключает ограничение на распространение бинарных пакетов. |
| `L10N`, `LINGUAS` | Языки локализации. Современные ebuild используют `L10N`, `LINGUAS` нужен только старым пакетам. |
| `LC_MESSAGES=C.UTF-8` | Сообщения Portage выводятся на английском (удобно при поиске ошибок). |
| `ACCEPT_LICENSE="*"` | Разрешает установку пакетов с любыми лицензиями, включая проприетарные. |
| `ACCEPT_KEYWORDS="amd64"` | Использовать стабильную ветку для amd64 (для тестовой — `~amd64`). |
| `GRUB_PLATFORMS="efi-64"` | Собрать GRUB для 64-битного UEFI. |
| `GENTOO_MIRRORS` | Зеркало для загрузки исходников (здесь — Яндекс). |
| `AMDGPU_TARGETS="gfx1010"` | Целевая архитектура GPU для ROCm/HIP: `gfx1010` — Navi 10 (RX 5700 / 5700 XT). Для другой карты укажите её код. |

---

## 📄 Лицензия

Конфиг предоставляется «как есть» (MIT). Само ядро Linux распространяется по GPL-2.0.
