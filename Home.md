Welcome to the F3FChrono wiki!

# How to emulate GPIO in python to be able to run the code on a normal computer (not a raspberry Pi)

The idea is to install a fake library called RPi which will emulate the raspbery GPIO library.
The code was found here : http://raspberry-python.blogspot.com/2013/01/rpigpio-limposteur.html

To make it easier to use, I packaged it into a library. Follow following steps to install and use it : 

* Download wheel package using following link (just download the whl file, don't try to extract it) : https://drive.google.com/open?id=1a3tOS5hngeumXQ20y4QtE4Z1eFMvEXYM
* Open a command prompt, move to the directory where you downloaded the whl file and install it using pip : 
   `pip install RPi-0.1-py3-none-any.whl`

# How to install numpy, scipy and pandas on Raspbian

On raspbian, numpy, scipy and pandas should not be installed using pip3 because compilation of scipy is very likely to fail because of the lack of memory.

First of all, uninstall all versions of numpy, scipy and pandas :
```
pip3 uninstall pandas
pip3 uninstall scipy
pip3 uninstall numpy
```

Then, install following packages :
```
sudo apt-get install libatlas-base-dev
sudo apt-get install python3-numpy python3-scipy python3-pandas
```

# How to install PyQt5 on Raspbian

```
sudo apt-get update
sudo apt-get install qt5-default pyqt5-dev pyqt5-dev-tools
sudo apt-get install python3-pyqt5.qtmultimedia
sudo apt-get install pulseaudio
```

# How to setup database

Basically the steps are (more detailled desciption for each steps to come below) :
* Install MariaDB (or MySQL) if not already installed
* Optional : install Mysql Workbench
* Create a mysql schema named f3f_chrono
* Create a mysql user named f3f_ctrl with password F3FCtrl
* Grant DELETE, EXECUTE, INSERT, SELECT, SHOW VIEW, UPDATE privileges to user f3f_ctrl on f3f_chrono schema
* Run one of the scripts located in F3FChrono/setup depending if you want to create only database structure or structure with a preloaded Event

I plan to create a script to to the 4 last points automatically but for the moment they must be done manually.

## Installing and configuring MariaDB

### On Ubuntu or Raspbian

```
sudo apt update
sudo apt install mariadb-server
```
In command line type :

```
sudo mysql -u root
```
In the mysql prompt :
```
CREATE USER 'f3f_ctrl'@'localhost' IDENTIFIED BY 'F3FCtrl';
source <path_to_F3FChrono_project>/setup/DatabaseStructureAndData.sql;
UPDATE `f3f_chrono`.`event` SET `name`='F3F Puy de Manse / Faisses 2019' WHERE `event_id`='1';
UPDATE f3f_chrono.round SET valid=1 WHERE event_id=1 AND round_number<=20;
ALTER TABLE `f3f_chrono`.`chrono` ADD COLUMN `mean_wind_speed` DOUBLE NULL AFTER `max_wind_speed`;
ALTER TABLE f3f_chrono.event ADD COLUMN bib_start INT NULL DEFAULT 0 AFTER max_interruption_time, ADD COLUMN flights_before_refly INT NULL DEFAULT 5 AFTER bib_start;
ALTER TABLE f3f_chrono.event ADD COLUMN dayduration INT NULL DEFAULT 1 AFTER flights_before_refly;
GRANT DELETE, EXECUTE, INSERT, SELECT, SHOW VIEW, UPDATE, LOCK TABLES ON f3f_chrono.* TO f3f_ctrl@localhost;
exit;
```
Starting mysql service :
```
sudo service mysql start
```


## Install Mysql Workbench to perform database configuration easily

### On Ubuntu

```
sudo apt update
sudo apt install mysql-workbench
```

## installing and configuring Django server
```
sudo apt install python3-django
```
### Start Django server
```
python manage.py runserver 0.0.0.0:8000
```

### Apply migrations to enable authentication

```
python3 manage.py migrate
```
### Create superuser

```
python3 manage.py createsuperuser
```

# Tools & Ressources
## How to resize the raspbian root partition
https://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition

## How to install display driver
all informations here : https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A)
### install driver
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD-show/
chmod +x LCD35-show 'only the first time
```
### Active display 3.5
```
./LCD35-show
if you want 180° orientation, it's necessary for race management PCB
./LCD35-show 180
```
### Active HDMI display
```
./LCD-hdmi
```

## How to create hotspot
ressources : https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md
apply to race management with USB dongle
```
sudo apt update
sudo apt install dnsmasq hostapd
sudo systemctl stop dnsmasq
sudo systemctl stop hostapd
```
### configure static IP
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
sudo nano /etc/dnsmasq.conf```
```
Adding informations below and save file
```
interface=wlan1
dhcp-range=192.168.1.1,192.168.1.10,255.255.255.0,24h
```
now, start dnsmasq
```
sudo systemctl start dnsmasq
```

### configuring access point
```
sudo nano /etc/hostapd/hostapd.conf
```
add informations below and save file
```
interface=wlan1
driver=nl80211
ssid=F3FCtrl
hw_mode=g
channel=7
wmm_enabled=0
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
### start it up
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

