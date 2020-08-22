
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