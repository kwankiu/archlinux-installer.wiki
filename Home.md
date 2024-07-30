# Welcome to the Arch Linux Installer Wiki for ARM (Aarch64)
This is where you will be able to find instructions on using the installer, booting your system, and a list of supported hardware, fixes, and general instructions as well as how to build installer images and other advanced instructions.

## About this project
![alt archlinux-arm logo](https://archlinuxarm.org/public/images/alarm.png)
### This project ([archlinux-installer](https://github.com/kwankiu/archlinux-installer)) is a community-built Arch Linux Installer for ARM (Aarch64) based devices

[![Total Github Downloads](https://img.shields.io/github/downloads/kwankiu/archlinux-installer/total.svg?&color=E95420&label=Total%20Downloads)](https://github.com/kwankiu/archlinux-installer/releases)
[![Sponsor This Project](https://img.shields.io/badge/Sponsor%20This%20Project-4CAF50)](https://github.com/sponsors/kwankiu)

## Overview of this wiki

* [Get the installer](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Get-the-installer) - Where can I get this installer? How to flash image?
* [Installation](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Installation) - There are so many install options. Which one should I pick?
* [General](https://github.com/kwankiu/archlinux-installer-rock5/wiki/General) - I have installed it, now what? How do I troubleshoot an issue?
* [Configuration Utility](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Configuration-Utility) - How do I configure my system? Is there a tool like [armbian-config](https://github.com/armbian/config), [rsetup](https://docs.radxa.com/en/radxa-os/rsetup/rsetup-tool), or [raspi-config](https://www.raspberrypi.com/documentation/computers/configuration.html)?
* [Advanced](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Advanced) - How to build a kernel? How to build my own image? I want to play with Linux command & coding!

## Supported devices:

### Rockchip
- Radxa Rock 5 series (Rock 5A/5B/5B Plus/5C/5D/ITX/CM5/NX5)
- Radxa Zero 3 Series (Zero 3W/3E)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- Khadas Edge Series (Edge 1/2)
- Orange Pi 5 series (Orange Pi 5/5B/5 Plus/5 Pro)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed%20for%20New%20Boards-F44336)
- NanoPi R6 Series (NanoPi R6C/R6S/NanoPC T6)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- ~~ArmSoM Sige Series (Sige7)~~
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- ~~FydeTab Duo~~
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)

### Raspberry Pi (boardcom)
- Raspberry Pi (4B/5B/Zero 2W & other aarch64 model)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)

### Asahi (apple silicon)
- Asahi (Apple Silicon Macs)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

### More Platforms/Devices
Adding support to a device/platform would requires some amount of work depending on the current software support status (open source? bootloader? kernel? drivers? requires any post installation? etc.) of that platform. There are a few ways to get your device/platform supported by this installer.

#### 1. Reaching out to project maintainer
- You can try asking if the project maintainer (currently @kwankiu) is interested in supporting a device/platform
- For this project, you may either open a github discussion post or I can be contacted via discord (@kwankiu.)

#### 2. Creating a Pull Request
- If you own the device/platform and would like to contribute, you are always welcomed to create a pull request.
- Make sure your device/platform has:
	 -  a compiled u-boot package or a UEFI firmware (if required)
	 - an actively maintained kernel (either a vendor kernel or the mainline kernel)
	 - the necessary firmware/drivers as well as post installation (if required)
- You can start by editing the [configuration files](https://github.com/kwankiu/archlinux-installer/tree/main/config) as well as the [build workflows](https://github.com/kwankiu/archlinux-installer/tree/main/.github/workflows)
- It is recommended to open a github discussion before you make a pull request
