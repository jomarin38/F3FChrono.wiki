# Quick start guide to use F3FChrono for a competition

* Before powering on the main chrono unit, plug the Blueway high power USB dongle so that the hotspot starts automatically.
* Power the main unit on (if you plan to use it for a long time, you can plug the secondary battery plug located on the bottom side of the main chrono unit
* Install anemometer and wind vane. Both are powered using the same battery (the orange one) and a Y cable.
* Anemometer will start automatically once plugged, there is nothing special to do here
* Wind vane has an ON/OFF switch. You can set the 0 angle while starting the device or by pressing the push button during about 10s with wind vane in correct position.
* External display for weather conditions has to be powered on and should start to display data automatically.
* On the main chrono unit, the program will start automatically at boot.
* If you are using wired buttons, you can use any of the buttons at base A or B. Just check that the wires are connected to the correct input (base A and B are labelled)
* It is highly recommended for the course director to use a wireless button instead of the button present on the man unit (this push button has rebound issues that may cause bugs)\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/7ce8c5df-249b-4c82-a12f-aba9ed25cefd)
* In the main screen, set the starting pilot number and any other setting that may be required :\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/f97d10dd-6d70-4edc-b37f-747019a8a206)
* Make sure that the correct contest is selected, then start the contest :\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/77ea4a3c-a7b4-4ef2-971a-9a37bb8b89da)
* Once the contest is launched, use the wireless button to start and validate the runs :\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/9e22b932-0c3d-47ce-aee1-cf1c23d2f164)
* If needed, the course director can give a refly, a penalty or a null flight before validating the run :\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/73b76656-ebfa-4232-befb-d65ed2351b81)
* If the run was launched by mistake or should for any reason be restarded without giving a refly, you can stop the contest, then start it again.\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/004d0a89-193a-4b68-abaa-789d378d5dfa)\
\

* At the end of the day, don't forget to validate the last flight !**

# Round cancellation
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/be4a42a5-78e9-451e-a9f0-097814c2a188)

# Group scoring
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/a659cfad-869e-4264-8ef4-90edde50abca)


# Webserver description

## Connect to the Wifi local network
If an external wifi dongle is connected to the USB port of the raspberry, you should be able to connect to following wifi network :
```
SSID : F3FCtrl
password : F3FPassword
``` 

The address of the webserver is visible on the main configuration page :\
![image](https://github.com/jomarin38/F3FChrono/assets/23299600/07d7cdbc-7cbc-4502-8273-198b3504f7d3)

Most probably, it should be : http://192.168.1.251:8000/administrator

If it is the first time you connect or you did not connect for a long time connect first to this page to authenticate :
http://192.168.1.251:8000/admin

## Create an event

https://github.com/jomarin38/F3FChrono/wiki/Create-a-new-event-in-the-device

## Export an event

https://github.com/jomarin38/F3FChrono/wiki/Export-functions    \
With default configuration, you need to export one round to F3XVault, then export to F3XVault will be done automatically at the end of each round.
If you restart the program, you will need to export one round manually again. The reason of this behavior is that your F3XVault password is not written on the disk and kept only in memory until the program stops.

## Correct or enter times manually

https://github.com/jomarin38/F3FChrono/wiki/Round-management-and-manual-corrections

## Set bib numbers

Two buttons in the management page of the event makes it possible to define bib numbers from an external tool :
![image](https://user-images.githubusercontent.com/23299600/161145219-72fa131b-9024-43e7-b5e3-7ca675934344.png)

Format of the exported csv file :
![image](https://user-images.githubusercontent.com/23299600/161145380-21ff94d5-52a5-49d5-8594-4a4b4cc26d21.png)

To use the Define bib numbers function, you will need to provide a csv file with the same format as the exported file. Order of the lines are not important, but you should not change the association between the id and the pilot name because the id is used to affect the bib number to the correct pilot.

When using the Define bib numbers function, the bibs will be updated in F3XVault if you provide F3XVault credentials.

Example of result after having defined the bib numbers :
![image](https://user-images.githubusercontent.com/23299600/161146194-8d624f27-1424-461d-9ee2-01851a193ef8.png)

Notice that the bib numbers (in blue) are now different from the entry order (first column).
