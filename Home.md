Welcome to the F3FChrono wiki!

# How to emulate GPIO in python to be able to run the code on a normal computer (not a raspberry Pi)

The idea is to install a fake library called RPi which will emulate the raspbery GPIO library.
The code was found here : http://raspberry-python.blogspot.com/2013/01/rpigpio-limposteur.html

To make it easier to use, I packaged it into a library. Follow following steps to install and use it : 

* Download wheel package using following link (just download the whl file, don't try to extract it) : https://drive.google.com/open?id=1a3tOS5hngeumXQ20y4QtE4Z1eFMvEXYM
* Open a command prompt, move to the directory where you downloaded the whl file and install it using pip : 
   `pip install RPi-0.1-py3-none-any.whl`


