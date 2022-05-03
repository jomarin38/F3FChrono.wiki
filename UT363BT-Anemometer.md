# UT363BT Anemometer software installation
if you use this bluetooth anemometer, you can find below installation for F3F Race Management
## library and UT363BT repository
```
pip3 install bluepy
#@your current folder
git clone https://github.com/sdaviet/UT363BT.git
```
## create desktop batch
```
cd Desktop
nano UT363BT.sh
in the file, add this two lines and save.
cd /home/pi/Documents/UT363BT
python3 UT363BT.py display
```
Change file property
```
chmod +x UT363BT.sh
```