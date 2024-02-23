## Installing hardware accelerated chromium
Rockchip SoC requires a patched version of chromium to support hardware video acceleration.

Install using `arch-rock-config`
```
arch-rock-config install chromium
```
For Wayland, if chromium does not launch after installation, this can be fixed by logout the system and login again.

Alternatively, you can install it manually with the package `chromium-mpp` from 7Ji repo (requires [additional configuration](https://github.com/7Ji-PKGBUILDs/chromium-mpp/blob/master/README.md)).

## Known Issues
### AP6275P WiFi + BT Module (Khadas Edge 2 & Orange Pi 5 Series)
## Edge2 Known Issues
Currently, on the Khadas Edge 2 (probably other devices with AP6275P as well) the WiFi will get disconnected after installation.
There seems to be issues with NetworkManager on `wpa_supplicant`, therefore we are using `iwd` by default.

### Fix for GUI WiFi settings
You might need to remove the configuation files from `netctl` for WiFi to work with NetworkManager / your Desktop Environment's WiFi settings.
```
sudo rm -rf /etc/netctl/*
```

If you do not use `netctl`, you may also remove it with the following command (note that `wifi-menu` requires `netctl` to work):
```
sudo pacman -R netctl
```

### Using `wifi-menu`
Alternatively, to connect to a WiFi, you may use with the following command:
```
sudo wifi-menu wlan0
```

For Bluetooth, if it doesnt start, manually start it using the following command:
```
sudo /usr/local/bin/bt_ap6275p.sh
```

## Troubleshooting

Here are some commands that may help you with troubleshooting:

### System

print system diagnostic messages
```
sudo dmesg
```
save system diagnostic messages to `dmesg.txt`
```
sudo dmesg > dmesg.txt
```

print system log entries
```
sudo journalctl
```
save system log entries to `log.txt`
```
sudo journalctl > log.txt
```

### Network / WiFi

list all available network interface
```
ls /sys/class/net/
```

print status of NetworkManager
```
sudo systemctl status NetworkManager
```

print configuration of NetworkManager
```
NetworkManager --print-config
```

### Bluetooth

print status of Bluetooth
```
sudo systemctl status bluetooth
```

print status of AP6275P bluetooth script
```
sudo systemctl status bt_ap6275p.service
```
