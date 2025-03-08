## Supported devices:

### Rockchip
- Radxa Rock 5 series (Rock 5A/5B/5B+/5C/5D/ITX/ITX+/CM5/NX5)
- Radxa Zero 3 Series (Zero 3W/3E)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)
- Khadas Edge Series (Edge 1/2)
- Orange Pi 5 series (Orange Pi 5/5B/5+/5 Pro/5 Max/CM5)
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

### Amlogic
- Radxa Zero Series (Zero 1/2 Pro)
![Planned](https://img.shields.io/badge/Planned-FFC400)
- Khadas VIM Series (VIM 3/4)
![Planned](https://img.shields.io/badge/Planned-FFC400)

### Allwinner
- NanoPi Neo Series (Neo 1/Air/Core/2)
![Planned](https://img.shields.io/badge/Planned-FFC400)
- Orange Pi Zero Series (Zero 1/Plus/Plus2/2/2W/3)
![Planned](https://img.shields.io/badge/Planned-FFC400)

### Raspberry Pi (boardcom)
- Raspberry Pi (3A+/3B+/4B/5B/Zero 2W/CM4/CM5)
![Testers Needed](https://img.shields.io/badge/Testers%20Needed-F44336)

### Asahi (apple silicon)
- Asahi (Apple Silicon Macs)
![Coming Soon](https://img.shields.io/badge/Coming%20Soon-4CAF50)

### Qualcomm
- x1e (X Elite)
![Planned](https://img.shields.io/badge/Planned-FFC400)

### Adding Support for New Devices/Platforms

Bringing a new device or platform into the fold takes some effort, depending on its current software support—like open-source status, bootloader availability, kernel maintenance, drivers, and any post-install tweaks. Want to see your favorite hardware supported by this installer? Here’s how you can make it happen:

#### 1. Submit a Pull Request
- **How**: If you’ve got the device and want to contribute, jump in with a pull request! You’re always welcome to join the fun.
- **What You’ll Need**:
  - A compiled U-Boot package or UEFI firmware (if the device requires it).
  - An actively maintained kernel—vendor-provided or mainline works.
  - Necessary firmware/drivers, plus any post-install steps if needed.
- **Where to Start**: Tweak the [configuration files](https://github.com/kwankiu/archlinux-installer/tree/main/config) and [build workflows](https://github.com/kwankiu/archlinux-installer/tree/main/.github/workflows).
- **Tip**: Kick off a GitHub discussion first to chat about your plan—it’ll smooth the process!

#### 2. Reach Out to the Project Maintainer
- **How**: Curious if I’d tackle a specific device or platform? Ask away! I’m @kwankiu, and you can ping me via:
  - A GitHub discussion post.
  - Discord (@kwankiu)—drop me a line!
- **Why**: I’m open to ideas, especially if it aligns with the project’s vibe—let’s see what we can cook up together.

#### Supporting This Project
Projects like this thrive on time, effort, and a passion for open-source—digging into hardware quirks, tweaking kernels, and crafting tools to bring Arch Linux to devices like the RK3588 and beyond. If you’d like to help keep it rolling, here’s how you can chip in:

- **Donations**: Every bit helps with costs (think test hardware or late-night fuel) and keeps the project growing. Loving the installer or the CoreOS idea? A small nudge via [Ko-fi](https://ko-fi.com/kwankiu) or [GitHub Sponsors](https://github.com/sponsors/kwankiu) goes a long way—no pressure, just thanks if you do!
- **Partnerships**: Got a device, platform, or vision to collab on? I’m keen to team up with vendors, hobbyists, or anyone eager to expand this project’s reach. Start a GitHub discussion or hit me up on Discord (@kwankiu) to brainstorm.

Big thanks for being part of this—whether you’re testing, coding, or just rooting for it. Let’s keep making Linux awesome!

#### Next Section: Get the Installer
[![Prev Page](https://img.shields.io/badge/Prev%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Home)
[![Next Page](https://img.shields.io/badge/Next%20Page-4CAF50)](https://github.com/kwankiu/archlinux-installer-rock5/wiki/Get-the-installer)