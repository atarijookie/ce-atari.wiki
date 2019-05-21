In short: most likely your distro have an `arm-linux-gnueabihf-gcc` one way or another. Usually it comes with a bunch of support packages like `linux-headers`, `gdb` or `glibc` but I don't recommend using it because there are slight differences (eabi vs gnueabi), you might generate sub optimal code (too generic ARM optimisations, using softfloat, not utilising the VFP FPU, ...) and most importantly, another set of bugs might arise from using different versions of each component so it's better to have at least *some* control over the build process.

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
