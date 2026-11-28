# Збірка Alpinoid-cuscoi

Ця інструкція описує, як зібрати Alpine Linux у boot-образ для Motorola Edge 50 Fusion (`cuscoi`) з Android 16. Проєкт поділений на три репозиторії:

- [Cuscoi-kernel](https://github.com/Alpinoid/Cuscoi-kernel) — конфігурація ядра, патчі пристрою та скрипт збірки.
- [Alpinoid-cuscoi](https://github.com/Alpinoid/Alpinoid-cuscoi) — Alpine rootfs, Wi‑Fi модулі та пакування boot-образу.
- [Alpinoid-build-guide](https://github.com/Alpinoid/Alpinoid-build-guide) — ця інструкція.

## Інструменти для збірки

Потрібен Linux-комп’ютер із Git, Python 3, make, cpio, `simg2img`, `debugfs` та стандартними залежностями для збирання ядра Android (зокрема flex, bison, bc, openssl і libelf development files). Також знадобляться відповідний Android Clang/LLVM 18, `mkbootimg`, `avbtool`, Alpine sysroot для aarch64 та Motorola CFC-прошивка саме для цього телефона. CFC-прошивка містить Adrastea firmware; вона не зберігається в цих репозиторіях.

## 1. Завантажити три репозиторії

Збережіть репозиторії в сусідніх каталогах:

```sh
mkdir alpinoid-cuscoi
cd alpinoid-cuscoi
git clone https://github.com/Alpinoid/Cuscoi-kernel.git
git clone https://github.com/Alpinoid/Alpinoid-cuscoi.git
git clone https://github.com/Alpinoid/Alpinoid-build-guide.git
```

Вкажіть шляхи до toolchain, Android-інструментів і Alpine sysroot. За замовчуванням скрипти шукають Clang у `../toolchain_repo/clang-r510928`, Android tools у `../tools_bin`, а Alpine sysroot у `/tmp/alpine_sysroot`:

```sh
export ANDROID_CLANG_DIR=/шлях/до/clang-r510928
export ANDROID_TOOLS_DIR=/шлях/до/android-tools
export ALPINE_SYSROOT=/шлях/до/aarch64-alpine-sysroot
```

## 2. Підготувати й зібрати ядро

```sh
cd Cuscoi-kernel
./scripts/prepare-kernel.sh
export ALPINOID_SYSTEM_DIR="$(cd ../Alpinoid-cuscoi && pwd)"
./build_kernel.sh
```

Скрипт завантажить Android common із тегом `android15-6.6.118_r00`, накладе патчі Cuscoi та збере `out/arch/arm64/boot/Image`. Не видаляйте каталог `out/`: репозиторій системи використає його для вбудовування Alpine initramfs.

## 3. Витягнути Wi‑Fi firmware телефона

```sh
cd ../Alpinoid-cuscoi
./scripts/extract-wifi-firmware.sh /шлях/до/каталогу_Motorola_CFC
```

У вказаному каталозі має бути файл `NON-HLOS.bin`. Скрипт витягне Adrastea firmware в initramfs. Ці файли залишаються локально й не додаються до Git.

## 4. Створити Android boot-образ

Якщо змінні зі шляхами до інструментів ще не задані, вкажіть їх у цьому shell, а тоді запустіть:

```sh
./build_alpinoid_boot.sh
```

Скрипт скомпілює консольну утиліту, запакує rootfs в initramfs, вбудує його разом із ядром і створить `Alpinoid-cuscoi/boot_alpinoid_cuscoi.img`.

## 5. Завантажити й перевірити

Для тестування завантажте образ без запису в розділ boot:

```sh
fastboot boot boot_alpinoid_cuscoi.img
```

Після завантаження перевірте, чи показує `nmtui` Wi‑Fi мережі, та запустіть `fastfetch`. OpenRC запускає `wpa_supplicant` перед NetworkManager, а NTP — після нього. Правильний час потрібен для завантаження пакетів Alpine через HTTPS.

---

# Build Alpinoid-cuscoi

This guide assembles the three Alpinoid repositories into an Alpine Linux boot image for the Motorola Edge 50 Fusion (`cuscoi`).

## Repositories

- [Cuscoi-kernel](https://github.com/Alpinoid/Cuscoi-kernel) — kernel configuration, device patch, and kernel build script.
- [Alpinoid-cuscoi](https://github.com/Alpinoid/Alpinoid-cuscoi) — Alpine root filesystem, Wi-Fi modules, and boot-image packaging.
- [Alpinoid-build-guide](https://github.com/Alpinoid/Alpinoid-build-guide) — this guide.

## Host tools

Use a Linux build host with Git, Python 3, make, cpio, `simg2img`, `debugfs`, and the usual Android kernel build dependencies (including flex, bison, bc, openssl, and libelf development files). You also need the matching Android Clang/LLVM 18 toolchain, `mkbootimg`, `avbtool`, an aarch64 Alpine sysroot, and the Motorola CFC package for this phone. The CFC package supplies the Adrastea modem firmware; it is not mirrored here.

## 1. Clone the repositories

Keep the three repositories as sibling directories:

```sh
mkdir alpinoid-cuscoi
cd alpinoid-cuscoi
git clone https://github.com/Alpinoid/Cuscoi-kernel.git
git clone https://github.com/Alpinoid/Alpinoid-cuscoi.git
git clone https://github.com/Alpinoid/Alpinoid-build-guide.git
```

Set the paths to your toolchain, Android tools, and Alpine sysroot. The defaults expect the Android Clang checkout at `../toolchain_repo/clang-r510928`, Android tools at `../tools_bin`, and Alpine sysroot at `/tmp/alpine_sysroot`:

```sh
export ANDROID_CLANG_DIR=/path/to/clang-r510928
export ANDROID_TOOLS_DIR=/path/to/android-tools
export ALPINE_SYSROOT=/path/to/aarch64-alpine-sysroot
```

## 2. Prepare and build the kernel

```sh
cd Cuscoi-kernel
./scripts/prepare-kernel.sh
export ALPINOID_SYSTEM_DIR="$(cd ../Alpinoid-cuscoi && pwd)"
./build_kernel.sh
```

This fetches Android common tag `android15-6.6.118_r00`, applies the Cuscoi patch, and builds `out/arch/arm64/boot/Image`. Keep the generated `out/` directory; the system repository uses it to embed the Alpine initramfs.

## 3. Extract the phone's Wi-Fi firmware

```sh
cd ../Alpinoid-cuscoi
./scripts/extract-wifi-firmware.sh /path/to/Motorola_CFC_directory
```

The CFC directory must contain `NON-HLOS.bin`. The script extracts the Adrastea firmware into the initramfs tree. These firmware files stay local and are excluded from Git.

## 4. Package the Android boot image

Set the shared tool paths in this shell if they are not already set, then run:

```sh
./build_alpinoid_boot.sh
```

The script compiles the console utility, packs the root filesystem into an initramfs, embeds it with the kernel Image, and writes `Alpinoid-cuscoi/boot_alpinoid_cuscoi.img`.

## 5. Boot and check

Test without flashing the boot partition:

```sh
fastboot boot boot_alpinoid_cuscoi.img
```

After boot, check `nmtui` for networks and use `fastfetch` to confirm the system. OpenRC starts `wpa_supplicant` before NetworkManager and starts NTP after NetworkManager; accurate time is needed for HTTPS Alpine package downloads.
