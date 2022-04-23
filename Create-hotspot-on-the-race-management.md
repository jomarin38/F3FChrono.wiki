# How to create hotspot
ressources : https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md
apply to race management with USB dongle
```
sudo apt update
sudo apt install dnsmasq hostapd
sudo systemctl stop dnsmasq
sudo systemctl stop hostapd
```
## configure static IP
```
sudo nano /etc/dhcpcd.conf
```
go to the end of file and add this line and save file
```
interface wlan1
    static ip_address=192.168.1.251/24
    nohook wpa_supplicant
```
restart dhcpcd service
```
sudo service dhcpcd restart
```
Configuring dhcp server
```
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
sudo nano /etc/dnsmasq.conf
```
Adding informations below and save file
```
interface=wlan1
dhcp-range=192.168.1.1,192.168.1.30,255.255.255.0,24h
```
now, start dnsmasq
```
sudo systemctl start dnsmasq
```

## configuring access point
```
sudo nano /etc/hostapd/hostapd.conf
```
add informations below and save file
```
interface=wlan1
ssid=F3FCtrl
hw_mode=g
channel=7
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=F3FPassword
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```
```
sudo nano /etc/default/hostapd
```
find the line #DAEMON_CONF and replace by information below and save file
```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```
## start it up
```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl start hostapd
```
check status to ensure they are active and running
```
sudo systemctl status hostapd
sudo systemctl status dnsmasq
```

# How install driver for TPLink AC1300 - Archer TU3
this wifi dongle working in Access point mode.
you can compile driver with procedure available on this link https://github.com/fastoe/RTL8812BU_for_Raspbian
