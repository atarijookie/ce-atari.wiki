In short: most likely your distro have an `arm-linux-gnueabihf-gcc` one way or another. Usually it comes with a bunch of support packages like `linux-headers`, `gdb` or `glibc`. This is fine and usable but you have to be cautious.

Let's look on the complete compiler name: arm-linux-gnueabihf-gcc. `arm` is clear, this is the target architecture. `linux` and `gnueabi` means that libc (the standard C library) assumes presence of an operating system and makes system calls for some tasks. In comparison `none` or `eabi` would mean that there is no operating present (so called bare metal). `hf` means presence of an floating point unit, its absence means using so called soft float emulation.

So can we take just the first `arm-linux-gnueabihf` toolchain we find and starting using it? No!

The biggest danger is in different _defaults_, in other words, for what platform your code is generated for by default. Usually, arm targets are configured to generate code for ARMv7 architecture while the first RPi is running on an ARMv6. Running such executable on RPi 1 could lead to an application crash.

RPi's compilers are usually configured with `--with-arch=armv6 --with-tune=arm1176jz-s --with-fpu=vfp --with-float=hard` (you can get this information by running `arm-linux-gnueabihf-gcc -v`), i.e. they bow to the lowest common denominator, the RPi 1. If this is not the case of your compiler, nothing is lost: you can enforce these flags in `CFLAGS` and `CXXFLAGS` respectively: `-march=armv6 -mtune=arm1176jzf-s -mfpu=vfp -mfloat-abi=hard -marm`. It's important you set this flags for every project you are cross-compiling.

Namely, if you see that your distribution offers a gcc for ARM and it's configured for armv7 by default, you shouldn't use its support libraries (glibc etc). On the other hand, this is important only if you use static linking (not our case) or shipping your product with other than system libraries (not our case either).

In Debian/Ubuntu/Travis the package to install is `g++-arm-linux-gnueabihf` (don't overlook the `hf`, there is a non-hf version available, too). It defaults to `--with-arch=armv7-a --with-fpu=vfpv3-d16 --with-float=hard --with-mode=thumb` so clearly, you have to override it in `CFLAGS`/`CXXFLAGS` as mentioned. If compiling a library, `arm-linux-gnueabihf-gcc` uses `/usr/arm-linux-gnueabihf` prefix.

I'm going to use `$HOME/gnu-tools` as my target directory and a build directory somewhere on my disk. I'm assuming we're in this build directory all the time.

# crosstool-ng

`git clone https://github.com/crosstool-ng/crosstool-ng.git`

`cd crosstool-ng`

`./bootstrap`

`./configure --prefix=$HOME/gnu-tools/ct-ng`

`make`

`make install`

`cd ..`

`export PATH=$HOME/gnu-tools/ct-ng/bin:$PATH`

# arm-rpi-linux-gnueabihf toolchain

`mkdir build`

`cd build`

`wget https://gist.githubusercontent.com/mikrosk/0ad09130e375e5022976dbcf69404c7c/raw/50e7e4d711f095ba4107013120720b348076a7e7/arm-rpi-linux-gnueabihf.config -O .config`

The config file based on various sources I found on the net, like this one: https://gist.github.com/h0tw1r3/19e48ae3021122c2a2ebe691d920a9ca and this one: https://github.com/raspberrypi/tools/blob/master/configs/arm-rpi-4.9.3-linux-gnueabihf.config. I've tweaked some versions to match the ones found in Raspbian (or be reasonably close).

`ct-ng upgradeconfig`

`ct-ng build`

(this will take a while...)

`cd ..`

`export PATH=$HOME/gnu-tools/arm-rpi-linux-gnueabihf/bin:$PATH`

(I recommend to put this into your `.bash_profile`)

`chmod -R +w $HOME/gnu-tools/arm-rpi-linux-gnueabihf`

(for some reason access is set to read only)

# bcm2835

`wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.50.tar.gz`

`tar xzf bcm2835-1.50.tar.gz`

`cd bcm2835-1.50`

`./configure --prefix=$HOME/gnu-tools/arm-rpi-linux-gnueabihf/arm-rpi-linux-gnueabihf --host=arm-rpi-linux-gnueabihf`

`make`

`make install`

`cd ..`

# zlib

`wget http://www.zlib.net/zlib-1.2.10.tar.gz`

(1.2.8 is not directly available but I don't think that's a problem)

`tar xzf zlib-1.2.10.tar.gz`

`cd zlib-1.2.10`

`CC=arm-rpi-linux-gnueabihf-gcc AR=arm-rpi-linux-gnueabihf-ar ./configure --prefix=$HOME/gnu-tools/arm-rpi-linux-gnueabihf/arm-rpi-linux-gnueabihf`

`make`

`make install`

`cd ..`

# openssl

`wget https://www.openssl.org/source/old/1.0.1/openssl-1.0.1t.tar.gz`

`tar xzf openssl-1.0.1t.tar.gz`

`cd openssl-1.0.1t`

`./Configure --prefix=$HOME/gnu-tools/arm-rpi-linux-gnueabihf/arm-rpi-linux-gnueabihf os/compiler:arm-rpi-linux-gnueabihf-gcc`

`make`

`make install`

`cd ..`

# curl

`wget https://curl.haxx.se/download/curl-7.38.0.tar.gz`

`tar xzf curl-7.38.0.tar.gz`

`cd curl-7.38.0`

`./configure --prefix=$HOME/gnu-tools/arm-rpi-linux-gnueabihf/arm-rpi-linux-gnueabihf --host=arm-rpi-linux-gnueabihf`

`make`

`make install`

`cd ..`

# ce_main_app

`cd <ce-atari.git>/ce_main_app`

`make CC=arm-rpi-linux-gnueabihf-gcc CXX=arm-rpi-linux-gnueabihf-g++ DISTRO=raspbian`

# Another approach: Raspberry official tools

This will stuck us with the official gcc-4.9 (which is rather outdated nowadays) and requires us having the RPi machine on the network but it is free of any compilation hassle.

`mkdir -p $HOME/Projects && cd $HOME/Projects && git clone https://github.com/raspberrypi/tools rpi-tools.git`

`ln -s $HOME/Projects/rpi-tools.git/arm-bcm2708/arm-linux-gnueabihf $HOME/gnu-tools/arm-linux-gnueabihf`

`export PATH=$HOME/gnu-tools/arm-linux-gnueabihf/bin:$PATH`

(I recommend to put this into your `.bash_profile`)

In the RPi shell:

1. `apt-get update && apt-get upgrade` (wont hurt)
1. `apt-get install libz-dev libcurl4-openssl-dev libssl-dev`

Back on the PC:

1. `scp -r root@RPI_MACHINE_IP:/usr/{include,lib,local/include,local/lib} $HOME/gnu-tools/arm-linux-gnueabihf/arm-linux-gnueabihf/sysroot/usr`
1. `cd $HOME/gnu-tools/arm-linux-gnueabihf/arm-linux-gnueabihf/sysroot/usr/include && ln -s arm-linux-gnueabihf/curl curl`

Compile `ce_main_app` as:

`make CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ DISTRO=raspbian_stretch`
