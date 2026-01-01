# Python 3.10.13 for ARMv6 (Raspberry Pi 1)

## Prerequisites

Update your system packages:

```bash
sudo apt update
```

## Installation Steps

### Install Build Dependencies

Install all required development libraries and tools:

```bash
sudo apt install -y build-essential libssl-dev zlib1g-dev \
    libffi-dev libsqlite3-dev libbz2-dev libncurses5-dev \
    libgdbm-dev libnss3-dev libreadline-dev wget \
    liblzma-dev tk-dev uuid-dev
```

### Download Python 3.10.13

Download and extract the Python source code:

```bash
cd /tmp
wget https://www.python.org/ftp/python/3.10.13/Python-3.10.13.tgz
tar -xzf Python-3.10.13.tgz
cd Python-3.10.13
```

### Configure and Build

Configure the build with optimized settings:

```bash
./configure --prefix=/usr/local \
    --enable-shared \
    --with-system-ffi \
    --with-system-expat \
    --enable-loadable-sqlite-extensions
```

Build Python (this may take several hours):

```bash
make -j1
```

### Install to Staging Directory

```bash
mkdir /tmp/python-staging
make DESTDIR=/tmp/python-staging altinstall
```

### Building a Debian Package (Optional)

To create a distributable `.deb` package, install FPM:

```bash
sudo apt install ruby ruby-dev rubygems build-essential
sudo gem install --no-document fpm
```

Then build the package:

```bash
fpm -s dir -t deb \
    -n python3.10 \
    -v 3.10.13 \
    --description "Python 3.10.13 interpreter for ARMv6 (Raspberry Pi 1)" \
    --license PSF \
    --maintainer "your-email@example.com" \
    -d libssl1.1 -d libffi7 -d libsqlite3-0 -d zlib1g -d libbz2-1.0 \
    --deb-compression none \
    -C /tmp/python-staging \
    usr/local/bin/python3.10 \
    usr/local/bin/pip3.10 \
    usr/local/lib/python3.10 \
    usr/local/lib/libpython3.10.so.1.0 \
    usr/local/lib/libpython3.10.so \
    usr/local/include/python3.10
```

Notes:
* Remember to update `your-email@example.com` with your actual email address.
* You can use the `--deb-compression none` flag for `fpm` to speed up building the .deb. This will result in a larger .deb file.
