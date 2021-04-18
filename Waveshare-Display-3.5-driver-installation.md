# How to install display driver
all informations here : https://www.waveshare.com/wiki/3.5inch_RPi_LCD_(B)
## install driver
it work for LCD 3.5 type B V2
```
git clone https://github.com/waveshare/LCD-show.git
cd LCD
-show
chmod +x LCD35B-show-V2 'only the first time

```
If you want to used the chrono in hdmi mode :  
```
nano boot/config-normal.txt
```

at the end of file add : 
enable_uart=1

## Active display 3.5
```
./LCD35B-show-V2
if you want 180° orientation, it's necessary for race management PCB
./LCD35B-show-V2 180
```
## Active HDMI display
```
./LCD-hdmi
```