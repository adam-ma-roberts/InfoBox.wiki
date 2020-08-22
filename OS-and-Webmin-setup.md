## Initial Installation 

Do the default Raspbian OS setup, 

Raspberry PI OS, lite is fine (450mb). 

We do not need GUI and can add this later if wanted, could do with saving space on the SD card so smaller OS is better. 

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

Upon your first login, check for and install needed Webmin updates. 
