It's actually quite easy.

1. Make sure you have plenty of space in both `/` and `/root`: https://coderwall.com/p/mhj8jw/raspbian-how-to-resize-the-root-partition-to-fill-sd-card
1. `apt-get update && apt-get upgrade` (wont hurt)
1. `apt-get install raspberrypi-kernel-headers`
1. `cd /lib/modules/$(uname -r)/build/arch && ln -s arm arm armv6l`

After that you shouldn't have any troubles. Be sure to use `raspberrypi-kernel-headers` and not the generic `linux-headers` package!

For instance, this is how I made my TL-WN823Nv2 wifi dongle working (it uses 8192**e**u driver, not 8192**c**u which is usually available in linux kernels):

1. `git clone https://github.com/Mange/rtl8192eu-linux-driver.git`
1. `cd rtl8192eu-linux-driver && make && make install`
1. reboot (or `modprobe 8192eu`)

After this, I got `wlan0` and could configure it easily. (not quite, see [#79](https://github.com/atarijookie/ce-atari/issues/79), had to edit /etc/wpa_supplicant/wpa_supplicant.conf by hand)