# SysDev

## Computer Systems Design

<p>System:<br>
• gem5 (Full system Simulation)<br>
• qemu (Full System Emulation)<br>
Development:<br>
• eclipse (Integrated Development Environment)<br>
• magic (Electronic Development Automation)</p>

## Build

### gem5

```
sudo apt install -y \
    build-essential \
    git \
    m4 \
    scons \
    zlib1g \
    zlib1g-dev \
    python3 \
    python3-dev \
    python3-venv \
    pkg-config
```

```
scons build/ALL/gem5.opt
```

<<<<<<< HEAD
=======
```
gem5 [option] configuration_file [configuration_arguments]
```

>>>>>>> 46d53e09915673797263598b64db34ea75912624
### qemu

```
sudo apt install -y \
    git \
    build-essential \
    gcc \
    g++ \
    make \
    ninja-build \
    meson \
    pkg-config \
    python3 \
    python3-dev \
    python3-venv \
    python3-pip \
    libglib2.0-dev \
    libpixman-1-dev \
    zlib1g-dev \
    libfdt-dev \
    flex \
    bison \
    gettext \
    libslirp-dev
```

```
<<<<<<< HEAD
=======
./configure
>>>>>>> 46d53e09915673797263598b64db34ea75912624
make
make install
```

<<<<<<< HEAD
### eclipse
=======
```
qemu [options] [device_options]
```

### theia
>>>>>>> 46d53e09915673797263598b64db34ea75912624

```
sudo apt install -y \
    git \
    curl \
    wget \
    build-essential \
    make \
    gcc \
    g++ \
    python3 \
    pkg-config \
    libx11-dev \
    libxkbfile-dev \
    libsecret-1-dev
```

```
npm run compile
```

### magic

```
sudo apt install -y \
    git \
    build-essential \
    m4 \
    python3 \
    tcsh \
    csh \
    libx11-dev \
    tcl-dev \
    tk-dev \
    libcairo2-dev \
    zlib1g-dev \
    libglu1-mesa-dev \
    libgl-dev \
    mesa-common-dev
```

```
<<<<<<< HEAD
=======
./configure
make
make install
```
>>>>>>> 46d53e09915673797263598b64db34ea75912624
