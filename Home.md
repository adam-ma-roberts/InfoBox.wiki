Welcome to the InfoBox wiki!

## Need Hardware

RaspberryPi 

A suitable Case 

A large MicroSD Card

You also need a way to write to the MicroSD card, 

> A SD Card reader / writer with a SD to MicroSD adapter. 

> A MicroSD card reader / writer. 

A small network cable

Hardware clock 

A USB GPS receiver


## Need Downloads 

Raspberry PI OS, lite is fine (450mb)

https://www.raspberrypi.org/downloads/raspberry-pi-os/

Raspberry Pi Imager, for your desktop OS (~20mb)

https://www.raspberrypi.org/downloads/

Putty, if your desktop is Windows (3mb)

https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

WinSCP, if your desktop is Windows (11mb)

https://winscp.net/eng/download.php

Webmin, Debian Package (~30mb)

http://www.webmin.com/

OpenSemanticSearch, Debian Package (400mb) 

https://opensemanticsearch.org/download/

CD3WD ISO Archive (25Gb)

https://archive.org/details/2012_cdw3d_dvd_set

Kiwix Readers 

https://www.kiwix.org/en/downloads/kiwix-reader/

Kiwix Server 

https://www.kiwix.org/en/downloads/kiwix-serve/

Zim data files 

https://download.kiwix.org/zim/

Maparative 

OSM Tiles zoom 1 to 10 

https://github.com/adam-ma-roberts/OSM-Wold-Tiles

OSM archives 

https://download.geofabrik.de/index.html

Leaflet

https://leafletjs.com/download.html


## Initial Installation 

Do the default Raspbian OS setup, 

https://www.raspberrypi.org/documentation/installation/installing-images/README.md 

Before your initial boot, enable SSH access headless from boot. 

Step 3 on https://www.raspberrypi.org/documentation/remote-access/ssh/ 

(add an empty file called "ssh" to the boot drive)

Then insert the MicroSD card, 

Plug it in to your router with the small network cable, 

Plug in the USB power cable. 

If your on a windows PC install Putty and WinSCP. 


## Initial Setup 

SSH in server "raspberrypi", user "pi", password "raspberry" 

After your first login you are encouraged to change your password. You don't have to, unless security is a big concern. 

first run OS updates, 

"sudo apt-get update"
"sudo apt-get upgrade"

then install webmin, 

"sudo apt-get install perl libnet-ssleay-perl openssl libauthen-pam-perl libpam-runtime libio-pty-perl apt-show-versions python" 
"wget http://prdownloads.sourceforge.net/webadmin/webmin_1.953_all.deb"
"sudo dpkg --install webmin_1.953_all.deb"

Now you can also use Webmin, in a web browser on your desktop go to, 

"https://raspberrypi:10000"

You use the same username and password that you use for SSH. 

Upon your first install