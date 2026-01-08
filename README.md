# How to fix Wifi MSI Vector A16 HX A8W problem in Linux

Instructions to fix Wifi issue with Linux and MSI Vector A16 HX A8W

If you have a MSI Vector A16 HX A8W Laptop, you installed Linux but the wifi doesnt work you are not alone.

The weirdest thing is in Ubuntu Live mode the internal Wifi card will work but once you install the system it will stop working. It wont allow you to activate your Wifi.

The reason seems to be related with some BIOS Firmware from MSI the are not fixed yet (January 2026).

After several hours the only solution I found was:

Buy a USB Wifi, I recommend https://www.tp-link.com/es/home-networking/adapter/archer-t2u-nano/ (less than 15USD).

You will need to deactivate (blacklist) the module of the internal Wifi card in the MSI Vector A16 HX A8W laptop:

```bash
echo 'blacklist mt7921e' | sudo tee /etc/modprobe.d/blacklist-mt7921e.conf
sudo update-initramfs -u
```

This will prevent your linux to activate the internal wifi during boot. Otherwise the hardware block of that internal Wifi will block also your new USB Wifi receiver.

In case in the future you want to re-activate the internal Wifi card (because a new version of BIOS is published by MSI) you can do by:

```bash
sudo rm /etc/modprobe.d/blacklist-mt7921e.conf
sudo update-initramfs -u
sudo reboot
```
