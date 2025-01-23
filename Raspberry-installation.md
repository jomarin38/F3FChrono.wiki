# How to emulate GPIO in python to be able to run the code on a normal computer (not a raspberry Pi)

The idea is to install a fake library called RPi which will emulate the raspbery GPIO library.
The code was found here : http://raspberry-python.blogspot.com/2013/01/rpigpio-limposteur.html

To make it easier to use, I packaged it into a library. Follow following steps to install and use it : 

* Download wheel package using following link (just download the whl file, don't try to extract it) : https://drive.google.com/open?id=1a3tOS5hngeumXQ20y4QtE4Z1eFMvEXYM
* Open a command prompt, move to the directory where you downloaded the whl file and install it using pip : 
   `pip install RPi-0.1-py3-none-any.whl`

# Enable hardware serial interfaces
On raspbian, it's necessary to enable serial for arduino link and spi for waveshare display with Raspberry Pi Configuration.

**Warning :** You should not enable the "shell accessible over serial" option. This would cause problems with /dev/ttyS0 access rigths.

Concerning waveshare display driver, you can use this [procedure](https://github.com/jomarin38/F3FChrono/wiki/Waveshare-Display-3.5-driver-installation).

on Ubuntu, enable non root access
`sudo usermod -a -G dialout $USER`

# Fix connection with arduino nano on ubuntu 22.04 

On ubuntu 22.04, it seems that /dev/USB0 port is in conflict with brltty

```
sudo apt remove brltty
```

source : https://forum.manjaro.org/t/cant-connect-serial-port-error-ch341-uart-disconnected-from-ttyusb0/87208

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
sudo apt-get install python3-numpy python3-scipy python3-pandas
```

# How to install PyQt5 on Raspbian

```
sudo apt-get update
sudo apt-get install qt5-default pyqt5-dev pyqt5-dev-tools
sudo apt-get install python3-pyqt5.qtmultimedia
sudo apt-get install pulseaudio
```
If sound is not working, start pulseaudio as a service running following command:

```
systemctl --user start pulseaudio.service
```

On ubuntu 24.04, if you have a problem with the sound, try this :

```
sudo apt install pulseaudio pulseaudio-module-bluetooth gstreamer1.0-pulseaudio
systemctl --user stop pipewire.socket pipewire-pulse.socket
systemctl --user disable pipewire.socket pipewire-pulse.socket
systemctl --user mask pipewire.socket pipewire-pulse.socket
systemctl --user enable pulseaudio.service pulseaudio.socket
systemctl --user start pulseaudio.service pulseaudio.socket
```
(source : https://www.reddit.com/r/Ubuntu/comments/1dhttkr/back_to_pulseaudio_2404/?rdt=40725)

# Redis, celery and rabbimq for async results sending and progressbars

**Redis :**
https://habilisbest.com/install-redis-on-your-raspberrypi

```
sudo apt install redis-server
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

**RabbitMQ :** 
Install
sudo apt-get install rabbitmq-server

Start on boot
sudo systemctl enable rabbitmq-server

Start now
sudo systemctl start rabbitmq-server

**Celery**

sudo apt-get -y install celery

# Download F3FChrono repository
On Documents folder or your :
```
git clone https://github.com/jomarin38/F3FChrono.git
```

Then, install F3FChrono library
```
pip3 install -e F3FChrono
```

# How to setup database

Basically the steps are (more detailled desciption for each steps to come below) :
* Install MariaDB (or MySQL) if not already installed
* Optional : install Mysql Workbench
* Create a mysql schema named f3f_chrono
* Create a mysql user named f3f_ctrl with password F3FCtrl
* Grant DELETE, EXECUTE, INSERT, SELECT, SHOW VIEW, UPDATE privileges to user f3f_ctrl on f3f_chrono schema
* Run one of the scripts located in F3FChrono/setup depending if you want to create only database structure or structure with a preloaded Event

If you are planning to run the webserver on a separate server, then you should activate remote access to your database :

Open `/etc/mysql/mariadb.conf.d/50-server.cnf` and comment the line `bind-address           = 127.0.0.1`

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
source <path_to_F3FChrono_project>/setup/F3FChronoGroupScoringStructureAndData.sql;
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
### On Ubuntu 22.04

```
sudo snap install mysql-workbench-community
sudo snap connect mysql-workbench-community:password-manager-service
sudo snap connect mysql-workbench-community:ssh-keys
```


# Create Django user to be able to access management views

## Apply migrations to enable authentication

```
python3 F3FChrono/F3FChrono/web/manage.py migrate
```
## Create superuser

```
python3 F3FChrono/F3FChrono/web/manage.py createsuperuser
```

## Create Django user

In all following lines, <webserver_ip> has to be replaced by your actual webserver ipn which is displayed in settings screen of F3FChrono program.

In a web browser, connect to following URL :

http://<webserver_ip>:8000/admin

Log in to Django administration page using Django admin credentials

Using, the interface, create a new user.

## Access to F3F Chrono administrative pages

go to following URL :
http://<webserver_ip>:8000/administrator

# To finish installation correctly : 
## HotSpot configuration
It's necessary to create [hotspot](https://github.com/jomarin38/F3FChrono/wiki/Create-hotspot-on-the-race-management)

## display
And install [the display driver](https://github.com/jomarin38/F3FChrono/wiki/Waveshare-Display-3.5-driver-installation#how-to-install-display-driver)

## batch files on desktop
### runchrono
```
cd Desktop
nano runchrono.sh
#in the file, add this two lines and save.
cd /home/pi/Documents/F3FChrono
python3 runchrono.py
```
Change file property
```
chmod +x runchrono.sh
```
### Display 3.5
```
cd Desktop
nano display3-5.sh
in the file, add this two lines and save.
cd /home/pi/Documents/LCD-show
./LCD35B-show-V2 180
```
Change file property
```
chmod +x display3-5.sh
```
### Display hdmi
```
cd Desktop
nano displayhdmi.sh
in the file, add this two lines and save.
cd /home/pi/Documents/LCD-show
./LCD-hdmi
```
Change file property
```
chmod +x displayhdmi.sh
```
## Connect UT363BT Anemometer
Follow this instruction [UT363BT Install](https://github.com/jomarin38/F3FChrono/wiki/UT363BT-Anemometer#ut363bt-anemometer-software-installation)