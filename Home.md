Welcome to the F3FChrono wiki!

# Features

This F3F chronometer and race management device has following functionalities :
* Graphical user interface on IPS color touchscreen (currently available in English or French)
* Can be used with base judges using regular "wired" buttons as well as automatic detection devices such as the picamtracker or both at the same time
* The source code as well as all technical specifications used to build it are released under GPL v3 license.

It can be used in F3F competition mode or in F3F training mode

## F3F competition mode

* Vocal announcement of countdowns and final flight time (currently available in English or French)
* Automatic storage of flight times and penalties in integrated database
* Integrated local webserver publishing the rankings of an event live on a local wifi network on the slope
* Advanced F3F competition management tasks are done through admin pages on the local webserver 
* Import / export of an event from / to F3X Vault

## F3F training mode

When used in training mode, the device will announce the time of the last 10 bases done every 4 bases.

## Main technical specifications

The device is based on a Raspberry Pi 3B+ which handle the graphical user interface as well as the database and the webserver. 

The timing system it self if done using an arduino nano. Wired buttons as well as the buzzer are plugged directly on the arduino device of reduce any latency as much as possible in competition mode.

The case is 3D printed and stl files are available in this wiki.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/chronoCaseFront.JPG)

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/chronoCaseBack.JPG)

## Future steps

* Interface with weather station
* Group scoring handling

# Global architecture

![image](https://github.com/jomarin38/F3FChrono/blob/master/doc/Race%20management%20Architecture.png)

# How to use it

## Webserver description

## Chrono graphical user interface description


# How to build it

[Build instructions](https://github.com/jomarin38/F3FChrono/wiki/How-to-build-it)

