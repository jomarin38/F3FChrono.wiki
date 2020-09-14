WORK IN PROGRESS

# Chrono graphical user interface description

![GUI documentation](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/gui/guiDocumentation.png)


# Webserver description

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

**WARNING :** Depending on the size of the event to import, the page can be long to load. Don't try to refresh the page or close the page until it is completed.

### Create an event from csv file

It is possible to create an event from scratch. In this case, you will need to provide the pilots name using a comma separated csv file following below format :

```
Pilot1_name, Pilot1_firstname
Pilot2_name, Pilot2_firstname
Pilot3_name, Pilot3_firstname
Pilot4_name, Pilot4_firstname
```
**WARNING :** If you create an event using a csv file, you will not be able to export the event to F3XVault

In the contest creation page, scroll down to the "Create an event from CSV section.
Fill all the fields and upload your csv file.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-CSV.JPG)

## Export an event

From the main page of the administrative web application, click on the event you want to manage
![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/manage-event.JPG)

### Export an event to f3xvault

An event can be exported to f3xvault either round by round or the full event in one click.

#### Export the full event to f3xvault in one click

You will find the button near the top of the event management page.
You can redo the process even if some rounds have already been exported to f3xvault. Existing rounds will be replaced by the one you have locally if they have the same round number.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/export_event_f3xvault.JPG)

#### Export the full event to f3xvault in one click

To export a single round to f3xvault scroll to the round list at the bottom of the page and click the appropriate button.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/export-round-f3xvault.JPG)

### Export a round to csv

You can export a single round to csv format, including indermediate times. Scroll to the round list at the bottom of the page and click the appropriate button.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/export-round-csv.JPG)

## Correct times

Sometimes it can be needed to correct times recorded in the device. For example if the time was incorrectly set to another person. Or if penalty has to be cancelled or a pilot has to refly because of a successful protest.

This can be done in the round page of the administrator web application.

Remark : To change the registered time for a pilot, you have to first give him a 0, then set him a new time.

![](https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/set-time-manually.JPG)
