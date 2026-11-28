# Alpinoid-cuscoi

## Підтримувані пристрої

| Виробник і модель | Кодова назва | Система | Ядро | Статус |
|---|---|---|---|---|
| Motorola Edge 50 Fusion | `cuscoi` | Alpine Linux у boot-образі Android 16 | Android common 6.6.118 | Завантажується; Wi‑Fi працює |

Наразі налаштовано лише цей пристрій. Для збірки використовуються три репозиторії:

- [Cuscoi-kernel](https://github.com/Alpinoid/Cuscoi-kernel) — конфігурація, патчі та скрипт збірки ядра.
- [Alpinoid-cuscoi](https://github.com/Alpinoid/Alpinoid-cuscoi) — Alpine rootfs, Wi‑Fi модулі та пакування boot-образу.
- [Alpinoid-build-guide](https://github.com/Alpinoid/Alpinoid-build-guide) — ця інструкція.

## Інструкція зі збірки

### Потрібні інструменти

Потрібен Linux-комп’ютер із Git, Python 3, make, cpio, `simg2img`, `debugfs` і залежностями для збірки ядра Android: flex, bison, bc, openssl та libelf development files. Також потрібні Android Clang/LLVM 18, `mkbootimg`, `avbtool`, Alpine sysroot для aarch64 та Motorola CFC-прошивка для цього телефона. CFC-прошивка містить Wi‑Fi firmware і не зберігається в репозиторіях.

### 1. Завантажити репозиторії

Збережіть їх у сусідніх каталогах:

```sh
mkdir alpinoid-cuscoi
cd alpinoid-cuscoi
git clone https://github.com/Alpinoid/Cuscoi-kernel.git
git clone https://github.com/Alpinoid/Alpinoid-cuscoi.git
git clone https://github.com/Alpinoid/Alpinoid-build-guide.git
```

Вкажіть шляхи до Android toolchain, Android-інструментів і Alpine sysroot. За замовчуванням скрипти шукають Clang у `../toolchain_repo/clang-r510928`, Android tools у `../tools_bin`, а Alpine sysroot у `/tmp/alpine_sysroot`:

```sh
export ANDROID_CLANG_DIR=/шлях/до/clang-r510928
export ANDROID_TOOLS_DIR=/шлях/до/android-tools
export ALPINE_SYSROOT=/шлях/до/aarch64-alpine-sysroot
```

### 2. Підготувати й зібрати ядро

```sh
cd Cuscoi-kernel
./scripts/prepare-kernel.sh
export ALPINOID_SYSTEM_DIR="$(cd ../Alpinoid-cuscoi && pwd)"
./build_kernel.sh
```

Скрипт завантажить Android common із тегом `android15-6.6.118_r00`, накладе патчі `cuscoi` та збере `out/arch/arm64/boot/Image`. Збережіть каталог `out/`: система використовує його на наступному кроці.

### 3. Витягнути Wi‑Fi firmware

```sh
cd ../Alpinoid-cuscoi
./scripts/extract-wifi-firmware.sh /шлях/до/каталогу_Motorola_CFC
```

У каталозі CFC має бути `NON-HLOS.bin`. Скрипт витягне Adrastea firmware в initramfs. Ці файли не додаються до Git.

### 4. Створити boot-образ

Запустіть команду з каталогу `Alpinoid-cuscoi`:

```sh
./build_alpinoid_boot.sh
```

Скрипт скомпілює консольну утиліту, запакує Alpine rootfs в initramfs, вбудує його разом із ядром і створить `boot_alpinoid_cuscoi.img` у каталозі `Alpinoid-cuscoi`.

### 5. Завантажити й перевірити

Перейдіть у каталог `Alpinoid-cuscoi` та завантажте образ для тестування без запису в розділ boot:

```sh
cd ../Alpinoid-cuscoi
fastboot boot boot_alpinoid_cuscoi.img
```

Після запуску перевірте доступні мережі через `nmtui` і систему командою `fastfetch`. OpenRC запускає `wpa_supplicant` перед NetworkManager, а NTP — після нього. Правильний час потрібен для завантаження пакетів Alpine через HTTPS.
