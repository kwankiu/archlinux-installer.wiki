## Installing Chromium

## Edge2 Known Issues
Currently, WiFi will get disconnected after installation.
There seems to be issues with NetworkManager on `wpa_supplicant`, therefore we are using `iwd` by default.
You might need to remove the configuation files from `netctl` for WiFi to work with GUI.
Alternatively, to connect to WiFi, you may use `wifi-menu` using the following command:
```
sudo wifi-menu wlan0
```