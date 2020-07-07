WORK IN PROGRESS
# BOM
[BOM & IO link](https://github.com/jomarin38/F3FChrono/blob/master/doc/Bilan%20IO%20%26%20BOM.pdf)

Before beginning the assembly, it's interesting to read this pdf.

# 3D printed parts
All parts can be printed in pla or petg with standard settings except when specified.
Stl files are available in this github repo :
https://github.com/jomarin38/F3FChrono/tree/master/case

## race management
the race management case is constituted in 3 parts with 2 display supports and a light cover.

[case bottom](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case.stl)

[case side](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case%20side.stl)

[case top](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case%20top.stl)

[display support1](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display%20support-1.stl)

[display support2](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display%20support-2.stl)

[Light cover](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/LightCover.stl)

Note : it's better to realize threads with tap on each holes for the complete assembly with screws.

[PhotStand adaptor example](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/adaptorForPhotoStand.stl)

## Buzzer

Buzzer case is constitued on 2 parts.

[case bottom](https://github.com/jomarin38/F3FChrono/blob/master/case/buzzer/bottom%20buzzer%20case.stl)

[case side](https://github.com/jomarin38/F3FChrono/blob/master/case/buzzer/Side%20buzzer%20case.stl)

Note : a switch allow to activate one or two buzzers.

## battery case

[part1](https://github.com/jomarin38/F3FChrono/blob/master/case/batteryCase/batteryCase-part1.stl)

[part2](https://github.com/jomarin38/F3FChrono/blob/master/case/batteryCase/batteryCase-part2.stl)

[part3 flex](https://github.com/jomarin38/F3FChrono/blob/master/case/batteryCase/batteryCase-part3-FLEX.stl)

[hex cell x2](https://github.com/jomarin38/F3FChrono/blob/master/case/batteryCase/hex_cellx2.stl)

Note : Hex cell can be changed with scad file available in the same folder

## base button

[part1](https://github.com/jomarin38/F3FChrono/blob/master/case/wiredButtons/Btn%20base%20case%20-%20part1.stl)

[part2](https://github.com/jomarin38/F3FChrono/blob/master/case/wiredButtons/Btn%20base%20case%20-%20part2.stl)

# Wiring instructions

## Chrono case

[PiHat](https://github.com/jomarin38/F3FChrono/blob/master/doc/Schematic%20design/PICamHat.pdf)

## Buzzer case

[buzzer card](https://github.com/jomarin38/F3FChrono/blob/master/doc/Schematic%20design/Buzzer%20110db.pdf)

## Base buttons

[base button](https://github.com/jomarin38/F3FChrono/blob/master/doc/Schematic%20design/base%20button.pdf)


# Raspberry installation instructions
## sdcard image
You can download [image file](https://drive.google.com/file/d/1FLcy1Y1mvfvYb9k6zpmPrH76s1PZwS27/view?usp=sharing) and copy with the right procedure following your OS ([Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md), [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)) on your raspberrypi sdcard (32GB).

Note : 
* disable console mode on RS232 line in file cmdline.txt `sudo nano /boot/cmdline.txt`
* and if you use shortcut batch on desktop to switch between HDMI or 3.5" touch panel, you must do the same things `nano /Documents/LCD-show/cmdline.txt`
* software version is not the last one. it's necessary to update with github. An github account is mandatory.
```
cd Documents/F3FChrono
git fetch
git pull
```

## manually installation
You can install and configure software from scratch [step by step](https://github.com/jomarin38/F3FChrono/wiki/Raspberry-installation)