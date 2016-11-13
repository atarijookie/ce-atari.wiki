It's actually quite easy.

1. Make sure you have plenty of space in both `/` and `/root`: https://coderwall.com/p/mhj8jw/raspbian-how-to-resize-the-root-partition-to-fill-sd-card
1. `apt-get update && apt-get upgrade` (wont hurt)
1. `apt-get install raspberrypi-kernel-headers`
1. `cd /lib/modules/$(uname -r)/build/arch && ln -s arm armv6l`

After that you shouldn't have any troubles. Be sure to use `raspberrypi-kernel-headers` and not the generic `linux-headers` package!

For instance, this is how I made my TL-WN823Nv2 wifi dongle working (it uses 8192**e**u driver, not 8192**c**u which is usually available in linux kernels):

1. `git clone https://github.com/Mange/rtl8192eu-linux-driver.git`
1. `cd rtl8192eu-linux-driver && make && make install`
1. reboot (or `modprobe 8192eu`)

After this, I got `wlan0` and could configure it easily. (not quite, see [#79](https://github.com/atarijookie/ce-atari/issues/79), had to edit /etc/wpa_supplicant/wpa_supplicant.conf by hand)

### Issue after rpi-update

If you install `rpi-update` (an automatic script to update firmware/kernel etc -- again, this is mainly because of lack of support for normal debian packages for the kernel) you'll soon notice that it does update the kernel but kernel headers are kept intact. What is not exactly cool because then you can't use your (previously working) kernel modules, as mine above.

The `rpi-update` developers [don't](https://github.com/Hexxeh/rpi-update/issues/55) give [a fuck](https://github.com/Hexxeh/rpi-update/issues/148) about that, you have two options:

1. get the headers manually: https://www.raspberrypi.org/forums/viewtopic.php?p=179845

1. or use another script, `rpi-source`: https://github.com/notro/rpi-source/wiki

`rpi-source` is fine except it downloads the whole freaking source tree, not just headers.

### Removing (hopefully) useless backups

See https://tech.enekochan.com/en/2014/03/07/delete-backups-after-rpi-update/ ... `rpi-update` backs up `/boot` and `/lib/modules`. You can safely delete those directories (with `.bak` suffix) plus `/lib/modules/<previous kernel version>` and `/lib/modules/<any version>-v7+` (if using RPi B+) if you don't see any strange behaviour, it will spare you a few megs.