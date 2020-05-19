[I am working from this setup guide](https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md)

### Update RPI
```shell
sudo apt update
sudo apt full-upgrade
```

### Install WIFI AP software
```shell
sudo apt install hostapd
```

### Enable WIFI AP software
```shell
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
```

### Install (DNS/DHCP) software for the wireless clients
```shell
sudo apt install dnsmasq
```
### Set wlan0 to use a static IP
```shell
sudo nano /etc/dhcpcd.conf
```
Go to the end of the file and add the following:
```shell
interface wlan0
    static ip_address=192.168.4.1/24
    nohook wpa_supplicant
```