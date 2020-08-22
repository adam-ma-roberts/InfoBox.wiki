
## Setup Folder Structure 

So you now need to setup your folder structure so that you can easily store and access data. 

You do this by creating a folder in the Root directory (/) 

I use "srv", sometimes it is there already, sometimes not. 

So in SSH type, 

"cd /" this changes directory you are looking at to Root.

"ls" this lists everything in the current directory. (not needed at this stage but nice)

"sudo mkdir srv" makes a new directory called "srv" 

"chown -r pi srv" this makes your user the owner of the folder srv and all sub folders 

"chmod -r 775 srv" this modifies the read / write permissions to the folder for you to write and everyone read 

"stat srv" this shows details about the "srv" folder, so you can check the permissions. 


## Apache Config 

We need to tell Apache webserver that it is allowed to use some other port, 

> 8181 - is going to be for Kiwix, but it will do this

> 8182 - is going to be for files, we do need to allow this

> 8183 - is possibly for SSL, later 

So got to the correct directory, 

"cd /etc/apache2/" this moves us to the Apache config files

"sudo nano ports.conf" this allows us to open and edit the ports config file. 

Use your arrow keys, navigate to under "Listen 80" 

and add a new line "Listen 8182"

Then again navigate to under "Listen 443" 

and add a new line "Listen 8183" 

Then press Ctrl + O (letter not number) to Output the file (save it), 

It will then ask about the file name, leave as is, we want to over write the file, so press Enter 

Then we want to leave nano editor, so pres Ctrl + X 

You now may want to reboot your RaspberryPi

"sudo reboot" 


## You can transfer some files over

Now you can use SCP (Win SCP on windows) to fill with your files. 

I normally make some sub folders 

> "Data" for CD3WD and other data sources

> "Geodata" for maps / mapping data 

> "Kiwix" for all the zim files and library 
