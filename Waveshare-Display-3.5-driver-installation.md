# How to install display driver
all informations here : https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(A)
## install driver
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD-show/
chmod +x LCD35-show 'only the first time
```
## Active display 3.5
```
./LCD35-show
if you want 180° orientation, it's necessary for race management PCB
./LCD35-show 180
```
## Active HDMI display
```
./LCD-hdmi
```