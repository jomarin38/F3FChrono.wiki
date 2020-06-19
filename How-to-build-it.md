WORK IN PROGRESS
# BOM
[BOM & IO link](https://github.com/jomarin38/F3FChrono/blob/master/doc/Bilan%20IO%20%26%20BOM.pdf)

Before beginning the assembly, it's interesting to read this pdf.

# 3D printed parts
## race management

[case bottom](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case.stl)

[case side](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case%20side.stl)

[case display support1](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display%20support-1.stl)

[case display support1](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Display%20support-2.stl)

[case top](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/Case%20top.stl)

[Light cover](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/LightCover.stl)

Note :
* you must realize threads with tap on each holes for the complete assembly with screws.

[PhotStand adaptor example](https://github.com/jomarin38/F3FChrono/blob/master/case/chrono/adaptorForPhotoStand)


## battery case


# Electronic
[PiHat](https://github.com/jomarin38/F3FChrono/blob/master/doc/Schematic%20design/PICamHat.pdf)

# Raspberry installation instructions
## sdcard image
You can download [image file](https://drive.google.com/file/d/1FLcy1Y1mvfvYb9k6zpmPrH76s1PZwS27/view?usp=sharing) and copy with the right procedure following your OS ([Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md), [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)) on your raspberrypi sdcard (32GB).

Note : 
* disable console mode on RS232 line in file cmdline.txt `sudo nano /boot/cmdline.txt`
* and if you use shortcut batch on desktop to switch between HDMI or 3.5" touch panel, you must do the same things `nano /Documents/LCD-show/cmdline.txt`

## manually installation
You can install and configure software step by step :
https://github.com/jomarin38/F3FChrono/wiki/Raspberry-installation