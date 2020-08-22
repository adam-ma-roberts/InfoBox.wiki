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

Upon your first login, check for and install needed Webmin updates. 


## Setup Folder Structure 

So you now need to setup your folder structure so that you can easily store and access data. 

You do this by creating a folder in the Root directory (/) 

I use "srv", sometimes it is there already, sometimes not. 

So in SSH type, 

"cd /" this changes directory you are looking at to Root.

"ls" this lists everything in the current directory. (not needed at this stage but nice)

"sudo mkdir srv" makes a new directory called "srv" 

"chown -r pi srv" this makes your user the owner of the folder srv and all sub folders 

"chmod -r 755 srv" this modifies the read / write permissions to the folder for you to write and everyone read 

"stat srv" this shows details about the "srv" folder, so you can check the permissions. 

Now you can use SCP (Win SCP on windows) to fill with your files. 

I normally make some sub folders 

> "Data" for CD3WD and other data sources

> "Geodata" for maps / mapping data 

> "Kiwix" for all the zim files and library 