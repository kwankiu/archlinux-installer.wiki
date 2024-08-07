# Installation
## Launch the installer

Boot to the image you just flashed:
1. Power ON your Device with the **Storage Device** and **Network Device** plugged in.
2. The installer may reboot your system once to install some required packages.
3. Then you should be welcomed with the installer's main menu.

<img src="https://i.imgur.com/hHD6wKi.jpeg" width="850">

## Connect to a network
- If you are using Ethernet, wait until you see `Internet Connected` on the top right corner.
- If you are using WiFi, head to `Network Options -> Connect to a WiFi` and connect your device to a WiFi with internet access.
- (If you have installed a supported WiFi adapter but still unable to setup WiFi, head to `Network Options -> Change WiFi adapter` and make sure it is set to the correct WiFi interface)

![Connect to a network](https://i.imgur.com/r7PY76a.gif)

## Install Arch Linux
- Now, once internet is connected, hit `Install Arch Linux`.
- If an update is available, hit `Update this Installer`, it will install the updates and reboot. Now, hit `Install Arch Linux` again.

![Install Arch Linux](https://i.imgur.com/WC7ZbyF.gif)

## Setup User, Language & Time Zone
- Now, select your preferred language, time zone, and user account settings.

![Setup User, Language & Time Zone](https://i.imgur.com/VTOoRYa.gif)

## Select Kernel & Desktop Environment
- Now, select a Linux Kernel to be installed.

Notes: Select the `(Recommended)` option if you are not sure about which kernel to choose.

- Next, select your favourite Desktop Environment to be installed.

![Select Kernel & Desktop Environment](https://i.imgur.com/HvcRHvc.gif)

## Installation Summary

- You will see an overview on what will be installed before the installation begins, hit `Install` to begin installation.
- If you changed your mind or missed something, you can always hit `Cancel` to start over.

![Installation Summary](https://i.imgur.com/KecwGYW.gif)

## Troubleshooting

1. If your first boot shows a user login screen instead, login to root/root and run `installer`.

2. If you get stuck while rebooting, unplug the power and power it on manually.

3. For WiFi support, please refer to [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/), [USB WiFi Support](https://github.com/morrownr/USB-WiFi/blob/main/home/USB_WiFi_Adapters_that_are_supported_with_Linux_in-kernel_drivers.md) & [Joshua's firmware](https://github.com/Joshua-Riek/firmware) (for rockchip SBCs) for supported WiFi adapter.

4. During the installation, your system may reboot serveral times.

5. Sometimes you may need to connect to WiFi again after a reboot.

6. After the installation finishes, you will need to connect to WiFi again.

#### Next Section: General
[![Prev Page](https://img.shields.io/badge/Prev%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Get-the-installer)
[![Next Page](https://img.shields.io/badge/Next%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/General)