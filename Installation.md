# Installation
## Launch the installer

### Option 1 : Bootable images
Boot to the image you just flashed, the system may reboot once to install some required packages, then you should be welcomed with the installer's main menu.

### Option 2 : Run the installer manually (Advanced)

1. Start from a clean Arch Linux ARM rootfs, optionally install:
- `dialog` (TUI Support)
- `wpa_supplicant` (WiFi Support)
- `growpart` (Resize Partition)
2. Login as `root`
3. Get this installer
```
# Download the Installer 
curl -LO https://raw.githubusercontent.com/kwankiu/archlinux-installer/main/arch-installer /usr/bin/installer
curl -LO https://raw.githubusercontent.com/kwankiu/acu/main/acu /usr/bin/acu
chmod +x /usr/bin/*
# Download Installer Configuration File
mkdir -p /usr/lib/installer/.acu/config
curl -LO https://raw.githubusercontent.com/kwankiu/archlinux-installer/main/config/acu_config.yaml /usr/lib/installer/.acu/config/config.yaml
```
4. Run this installer
```
installer
```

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

## Installation

#### Next Section: General
[![Prev Page](https://img.shields.io/badge/Prev%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Get-the-installer)
[![Next Page](https://img.shields.io/badge/Next%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/General)
