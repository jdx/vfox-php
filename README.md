# vfox-php

A [vfox](https://github.com/version-fox/vfox) / [mise](https://mise.jdx.dev) plugin for managing [PHP](https://www.php.net/) versions.

## Features

- **Dynamic version fetching**: Automatically fetches available versions from PHP's GitHub repository
- **Always up-to-date**: No static version list to maintain
- **Compiles from source**: Uses official PHP source releases on Linux and macOS
- **Prebuilt on Windows**: Installs the official binaries from [windows.php.net](https://windows.php.net/download/)
- **Automatic Composer**: Installs Composer after PHP
- **Cross-platform**: Works on Linux, macOS and Windows

## Requirements

### macOS (Homebrew)

```bash
xcode-select --install
brew install autoconf bison re2c pkg-config \
    libxml2 openssl@3 icu4c zlib libzip oniguruma \
    freetype jpeg libpng webp gmp libsodium readline bzip2
```

### Debian/Ubuntu

```bash
sudo apt-get install build-essential autoconf bison re2c pkg-config \
    libxml2-dev libssl-dev libicu-dev libzip-dev libonig-dev \
    libcurl4-openssl-dev libpng-dev libjpeg-dev libfreetype6-dev \
    libwebp-dev libgmp-dev libsodium-dev libreadline-dev libbz2-dev \
    libsqlite3-dev zlib1g-dev
```

### RHEL

```bash
# libzip-devel and oniguruma-devel come from CodeReady Builder; re2c and
# libsodium-devel from EPEL (replace 9 with your major version)
sudo subscription-manager repos --enable codeready-builder-for-rhel-9-$(arch)-rpms
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
sudo dnf groupinstall "Development Tools"
sudo dnf install autoconf bison re2c pkgconfig gcc-c++ \
    libxml2-devel openssl-devel libicu-devel libzip-devel oniguruma-devel \
    libcurl-devel libpng-devel libjpeg-devel freetype-devel \
    libwebp-devel gmp-devel libsodium-devel readline-devel bzip2-devel \
    sqlite-devel zlib-devel
```

### CentOS Stream/AlmaLinux/Rocky Linux

```bash
# libzip-devel and oniguruma-devel come from CRB; re2c and libsodium-devel from EPEL
sudo dnf install dnf-plugins-core
sudo dnf config-manager --set-enabled crb
sudo dnf install epel-release
sudo dnf groupinstall "Development Tools"
sudo dnf install autoconf bison re2c pkgconfig gcc-c++ \
    libxml2-devel openssl-devel libicu-devel libzip-devel oniguruma-devel \
    libcurl-devel libpng-devel libjpeg-devel freetype-devel \
    libwebp-devel gmp-devel libsodium-devel readline-devel bzip2-devel \
    sqlite-devel zlib-devel
```

### Fedora

```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install autoconf bison re2c pkgconfig gcc-c++ \
    libxml2-devel openssl-devel libicu-devel libzip-devel oniguruma-devel \
    libcurl-devel libpng-devel libjpeg-devel freetype-devel \
    libwebp-devel gmp-devel libsodium-devel readline-devel bzip2-devel \
    sqlite-devel zlib-devel
```

### Windows

No build tools are needed, but PHP needs the Microsoft Visual C++
Redistributable (Visual Studio 2015–2022 or later) for its architecture:

```powershell
winget install Microsoft.VCRedist.2015+.x64
```

Windows uses the official non-thread-safe x64 builds from
[windows.php.net](https://windows.php.net/download/) (Windows on ARM runs the
x64 build under emulation). The plugin writes a `php.ini` next to `php.exe` that
sets `extension_dir` and enables the extensions the build ships among the ones
listed under [Included Extensions](#included-extensions), and installs Composer
as `composer.bat`. Versions windows.php.net does not publish, such as release
candidates, cannot be installed on Windows.

## Installation

### With mise

```bash
mise install php@latest
mise install php@8.4.17
mise install php@8.3.15
```

### With vfox

```bash
vfox add php
vfox install php@latest
```

## Usage

```bash
# List all available versions
mise ls-remote php

# Install a specific version
mise install php@8.4.17

# Set global version
mise use -g php@8.4.17

# Set local version (creates .mise.toml)
mise use php@8.4.17
```

## Environment Variables

This plugin sets the following environment variables:

- `PATH` - Adds the PHP bin and sbin directories
- `LD_LIBRARY_PATH` - Adds PHP lib directory (Linux only)

## Configuration

### Custom configure options

Add extra configure options:

```bash
PHP_EXTRA_CONFIGURE_OPTIONS="--with-pdo-sqlite" mise install php@8.4.17
```

Or override all configure options (prefix is always added):

```bash
PHP_CONFIGURE_OPTIONS="--with-openssl --enable-mbstring" mise install php@8.4.17
```

To set them in `mise.toml` instead, use `install_env`:

```toml
[tools]
"php" = { version = "8.4.17", install_env = { PHP_EXTRA_CONFIGURE_OPTIONS = "--with-pdo-sqlite" } }
```

## Included Extensions

The default build includes many common extensions:

- **Database**: mysqli, pdo_mysql, pdo_pgsql (if libpq available)
- **String**: mbstring, intl, gettext, iconv
- **Compression**: zlib, bz2, zip (if libzip is available, on both macOS and Linux)
- **Crypto**: openssl, sodium
- **Graphics**: gd (with freetype, jpeg, png, webp)
- **Other**: curl, bcmath, calendar, exif, fpm, pcntl, soap, sockets

## How It Works

This plugin:

1. Fetches available versions from [github.com/php/php-src](https://github.com/php/php-src) tags
2. Downloads the source tarball for the requested version
3. Patches releases that need it to build with current libraries (see [Older PHP versions](#older-php-versions)), then runs `./buildconf --force` to generate configure script
4. Configures with platform-appropriate options
5. Compiles with `make && make install`
6. Installs Composer

On Windows, steps 2–5 are replaced by downloading the prebuilt zip (verified
against windows.php.net's `sha256sum.txt` for supported releases) and writing
a `php.ini`.

### Older PHP versions

PHP 8.0 and older no longer get updates from the PHP project, and their source
does not compile as released with current compilers, OpenSSL 3, ICU or libxml2.
For PHP 7.4 to 8.2 the plugin compiles in C17 mode and, where a release needs
it, applies small fixes taken from later PHP releases before running
`buildconf`. OpenSSL 1.1 is not needed. OpenSSL 3 turns some old algorithms off
by default (such as RC4 and Blowfish), so they are missing from `openssl_*`
functions compared to a build against 1.1.

## Troubleshooting

### Missing dependencies on macOS

If you see errors about missing libraries, install them via Homebrew:

```bash
brew install libxml2 openssl@3 icu4c
```

### Configure fails with "Package not found"

Make sure pkg-config can find your libraries. The plugin sets PKG_CONFIG_PATH automatically for Homebrew packages, but you may need to install `pkg-config`:

```bash
brew install pkg-config
```

### Build takes a long time

PHP compilation typically takes 5-15 minutes depending on your hardware. The plugin uses parallel compilation (`make -j`) to speed this up.

## License

MIT License - see [LICENSE](LICENSE) for details.
