Welcome to the F3FChrono wiki!

# Features

This F3F chronometer and race management device has following functionalities :
* Can be used with base judges using regular "wired" buttons as well as automatic detection devices such as the picamtracker or both at the same time
* Graphical user interface on IPS color touchscreen (currently available in English or French) for race management
* The source code as well as all technical specifications used to build it are released under GPL v3 license.

It can be used in contest mode or in training mode

## F3F contest mode

* Vocal announcement of countdowns and final flight time (currently available in English or French)
* Automatic storage of flight times and penalties in integrated database
* Integrated local webserver publishing the rankings of an event live on a local wifi network on the slope
* Advanced F3F competition management tasks are done through admin pages on the local webserver 
* Import / export of an event from / to F3X Vault

Click on the image below to view it in action :
[![Contest mode video](https://img.youtube.com/vi/ne2QhDw8Fm8/0.jpg)](https://www.youtube.com/watch?v=ne2QhDw8Fm8)

## F3F training mode

When used in training mode, the device will announce the time of the last 10 bases done every 4 bases.
For the moment, flights logs in training mode are not stored in the database.

Click on the image below to view it in action :
[![Contest mode video](https://img.youtube.com/vi/f8rWGvN-j7Q/0.jpg)](https://www.youtube.com/watch?v=f8rWGvN-j7Q)

## Main technical specifications

The device is based on a Raspberry Pi 3B+ which handle the graphical user interface as well as the database and the webserver. 

The timing system it self if done using an arduino nano. Wired buttons as well as the buzzer are plugged directly on the arduino device of reduce any latency as much as possible in competition mode.

The case is 3D printed and stl files are available in this wiki.

Power supply is provided by an external battery pack  (5.5V-26V if you are using the UBEC provided in the BOM).

If you plan to use it with wireless buttons or automatic base detectors or to use the webserver, you will need to plug an external high power wifi dongle. It is recommended to place the wifi antenna as high as possible.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/chronoCaseFront.JPG)

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/chronoCaseBack.JPG)

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/chronoGlobalView.JPG)

## Current status

At the moment, the device has been tested on few slopes during training sessions in both training and competition mode. However it has not be used during a real competition event yet.

## Future steps

This project is still under development. The two main features that should be available soon are :
* Interface with weather station to get wind statistics
* Group scoring handling
* Wireless button to be able to control the unit while flying

# Global architecture

![image](https://github.com/jomarin38/F3FChrono/blob/master/doc/Race%20management%20Architecture.png)

# How to use it

## Connect to the Wifi local network
If an external wifi dongle is connected to the USB port of the raspberry, you should be able to connect to following wifi network :
```
SSID : F3FCtrl
password : F3FPassword
``` 

## Create a new event
There are 2 ways to create a new event in the system : from F3XVault or from csv

### Create an event by downloading it from F3XVault
This is the preferred method for a real competition. This is the only method which enables the "export to F3XVault" functionality.

* Make sure you have enabled the web server option in the configuration
* Connect to administrative page : http://<webserver_ip>:8000/administrator (web server IP can be found in the configuration page)
* Enter your credentials to access management web application
* Click on "Create Event"
![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-1.JPG)
* Enter your F3X Vault credentials as well as the F3XVault id of the contest you want to import (it can be found in the address bar of your browser as shown in the picture below)
![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-F3XVault.JPG)

### Create an event from csv file

## Webserver description

## Chrono graphical user interface description


# How to build it

[Build instructions](https://github.com/jomarin38/F3FChrono/wiki/How-to-build-it)

