# Get the installer

## Option 1 : Prebuilt images (Recommended)

### For All devices

Our [prebuilt image](https://github.com/kwankiu/archlinux-installer/releases/latest) are available for downloads, you can flash it (using [RPI Imager](https://www.raspberrypi.com/software/), [balenaEtcher](https://etcher.balena.io/), etc) to your storage device.

### Radxa Rock 5 series

Images for Radxa Rock 5 series are available on the [RPI Imager repository](https://forum.radxa.com/t/i-made-a-community-images-repository-for-rpi-imager/20080).

### Khadas Edge 2

~~Images for Khadas Edge 2 are available on [OOWOW](https://docs.khadas.com/software/oowow/getting-started).~~

![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

### Asahi (apple silicon)

There are no images available for Asahi.

[However, you can install Arch Linux ARM using the dev version of Asahi Installer. After that, you can download and run this installer.](https://github.com/kwankiu/archlinux-installer/discussions/40#discussion-6456051)

![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

## Option 2 : Run the installer manually (Advanced)

1. Start from a clean Arch Linux ARM rootfs, optionally install:
- `dialog` (TUI Support)
- `wpa_supplicant` (WiFi Support)
- `growpart` (Resize Partition)
2. Login as `root`
3. Get this installer
```
# Download the Installer 
curl -L https://raw.githubusercontent.com/kwankiu/archlinux-installer/main/arch-installer -o /usr/bin/installer
curl -L https://raw.githubusercontent.com/kwankiu/acu/main/acu -o /usr/bin/acu
chmod +x /usr/bin/*
# Download Installer Configuration File
mkdir -p /usr/lib/installer/.acu/config
curl -L https://raw.githubusercontent.com/kwankiu/archlinux-installer/main/config/acu_config.yaml -o /usr/lib/installer/.acu/config/config.yaml
```
4. Run this installer
```
installer
```

## Option 3: The `create-installation-media` tool (Advanced)

You can build your own image or flash the Installer to your disk directly by using the `create-installation-media` tool

Usage of the tool is documented at the [Advanced](https://github.com/kwankiu/archlinux-installer/wiki/Advanced) page.

#### Next Section: Installation
[![Prev Page](https://img.shields.io/badge/Prev%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Supported-devices)
[![Next Page](https://img.shields.io/badge/Next%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Installation)