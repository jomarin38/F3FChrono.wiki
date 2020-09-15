## Create a new event
There are 2 ways to create a new event in the system : from F3XVault or from csv

### Create an event by downloading it from F3XVault
This is the preferred method for a real competition. This is the only method which enables the "export to F3XVault" functionality.

* Make sure you have enabled the web server option in the configuration
* Connect to administrative page : http://<webserver_ip>:8000/administrator (web server IP can be found in the configuration page)
* Enter your credentials to access management web application
* Click on "Create Event"
<kbd>
  <img src="https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-1.JPG">
</kbd>
* Enter your F3X Vault credentials as well as the F3XVault id of the contest you want to import (it can be found in the address bar of your browser as shown in the picture below)
<kbd>
  <img src="https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-F3XVault.JPG">
</kbd>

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

<kbd>
  <img src="https://github.com/jomarin38/F3FChrono/blob/master/doc/images/screenshots/web/createEvent-CSV.JPG">
</kbd>
