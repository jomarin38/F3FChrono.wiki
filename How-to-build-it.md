WORK IN PROGRESS

# 3D printed parts
## race management
[case bottom](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case.stl)
[case side](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case side.stl)
[case top](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case top.stl)
[display support 1](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display support-1.stl)
[display support 2](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display support-2.stl)
[LightCover](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/LightCover.stl)
[Multiplex plug holder for buzzer connexion](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/multiplexPlugHolder)

Note :
* you must realize thread with tap on each hole for the complete assembly with screws.

[PhotStand adaptor example](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/adaptorForPhotoStand)


##battery case


# Electronic
[PiHat](https://github.com/jomarin38/F3FChrono/blob/master/doc/Schematic%20design/PICamHat.pdf)

# Raspberry installation instructions
## sdcard image
You can download [image file](https://drive.google.com/file/d/1FLcy1Y1mvfvYb9k6zpmPrH76s1PZwS27/view?usp=sharing) and copy on your raspberrypi sdcard (32GB).

Note : 
* disable console mode on RS232 line in file cmdline.txt `sudo nano /boot/cmdline.txt`
* and if you use shortcut batch on desktop to switch between HDMI or 3.5" touch panel, you must do the same things `nano /Documents/LCD-show/cmdline.txt`

## manually installation
You can install and configure software step by step :
https://github.com/jomarin38/F3FChrono/wiki/Raspberry-installation