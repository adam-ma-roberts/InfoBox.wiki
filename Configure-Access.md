Access Webmin, by going to https://raspberrypi:10000 with a web browser 

If you can't connect then check both your raspberrypi and your computer are connected to the same network. 

Login with your normal username (pi) and password (raspberry) 

On your first login, it can take a few minuets to sort itself out. 

Run any updates it suggests. You may loose connection temporarily, give it a minuet. 

## SAMBA 

So that the main data can be accessed over a windows network directly (mac and linux also support reading SAMBA shares, there are also IOS and Android apps to do so as well). 

In Webmin, find "Unused Modules" in the menu and then select "Samba Windows File Sharing" 

Click "install now", and wait a minuet, when the list comes up press "install now" again. 

Click "Create a new file share", 

Name it as you please, 

Directory to share : /srv/

Auto create directory : no

Click "Create"

Click on "File Share Defaults" then "Security and Access control" 

Change, Guest Access? to yes and then click "Save" and "Return to share list"

Then "Restart Samba Servers"

You should now be able to navigate in windows explorer to \\raspberrypi\ and see your share


## Apache 

So that the main data can be accessed by a web browser 

Again in Webmin, in the left menu, "Servers" and "Apache Webserver" 

Choose "Create Virtual Host", 

On Port input 8182

Document Root choose /srv/ 

Select "Create" 

Then go to "System", "Bootup and Shutdown" 

Select "Apache2" and "Apache2.service" and then go to the bottom and click restart


## Directory listings 

So that all files can be accessed viewed 