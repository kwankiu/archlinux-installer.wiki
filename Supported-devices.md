## Supported devices:

### Rockchip
- Radxa Rock 5 series (Rock 5A/5B/5B Plus/5C/5D/ITX/CM5/NX5)
- Radxa Zero 3 Series (Zero 3W/3E)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- Khadas Edge Series (Edge 1/2)
- Orange Pi 5 series (Orange Pi 5/5B/5 Plus/5 Pro/5 Max/CM5)
- NanoPi R6 Series (NanoPi R6C/R6S/NanoPC T6)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- ArmSoM Sige Series (Sige7/Aim7/W3)

- Radxa Rock 2 series (Rock 2A/2F)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- Radxa Rock 3 series (Rock 3A/3B/3C/CM3)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- Radxa Rock 4 series (Rock 4A/4A+/4B/4B+/4C+/4SE)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- FydeTab Duo
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)

### Amlogic
- Radxa Zero Series (Zero 1/2 Pro)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)
- Khadas VIM Series
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

### Allwinner
- NanoPi Neo Series (Neo 1/Air/Core/2)
![Planned](https://img.shields.io/badge/Planned-4CAF50)
- Orange Pi Zero Series (Zero 1/Plus/Plus2/2/2W/3)
![Planned](https://img.shields.io/badge/Planned-4CAF50)

### Raspberry Pi (boardcom)
- Raspberry Pi (3A+/3B+/4B/5B/Zero 2W/CM4/CM5)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)

### Asahi (apple silicon)
- Asahi (Apple Silicon Macs)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

### Qualcomm
- x1e (X Elite)
![Planned](https://img.shields.io/badge/Planned-4CAF50)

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

#### Next Section: Get the Installer
[![Prev Page](https://img.shields.io/badge/Prev%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Home)
[![Next Page](https://img.shields.io/badge/Next%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Get-the-installer)