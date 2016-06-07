#About the Repository

##**Instagram Folder**

This folder contains following.

**Files:**

	scraper.php        
	receive.php
	display.php
	index.html
	browser.sh

**Folders:**

	pictures/          #empty
	emoji/             
	
These files are intended to be split up between server and client (Raspberry Pi) however they can be run on a single system within the root directory of a web server such as that of the Pi (*/var/www/html*/).

###**Scraper.php**

	scraper.php
Scrapes any number of public Instagram accounts. All images are saved to the directory *pictures/* with a folder created inside for each account scraped. E.g. *pictures/exampleaccount/*. 

The *pictures/* directory must be created before running the file or a missing file error will be thrown. Within each folder, 12 images will be saved with the naming format of name_number, e.g. *exampleaccount_1.jpeg*.

 Along with the 12 images, a JSON file is saved which contains photo caption, number of likes, number of comments & posting date. This file should be placed within the directory */var/www/html/*. 
 
 ###**receive.php**
	
	receive.php
Opens each *pictures/exampleaccount* folder and copies each file and JSON into the new directory *saved/*. The folder *saved/* must be present before executing this file. 

At the end of executing this file, *saved/* will contain all images from all the scraped accounts (maintaining naming convention) along with associative JSON files. 

###**display.php**

	display.php
This file looks in the newly created *saved/* directory. From this it firstly merges all separate JSON files into one and saves it in *saved/*. An array of images is built and then randomised to create a playing order. For each image within the array, it's associative JSON data is parsed so that captions, likes, comments and date of posting can be accessed. This data is then written into various variables which are subsequently written into html coding for file writing. The output of this file is *index.html*. 

###**index.html**

	index.html
Contains the output of *display.php*. A full html document appropriate for display full screen within a web browser. Included as an example output.

###**browser.sh**

	browser.sh
Script to run the epiphany browser in full screen mode to display *index.html*. Uses images from the *saved/* directory in *var/www/html/* web server directory. 

###**pictures/**

	/pictures
Synced folder from ServerPi which contains all the pictures and JSON files scaped from Instagram. 

###**emoji/**

	emoji/
Contains all the files used for parsing Instagram captions within *scraper.php*. Removes emoji's from the text. 

###**Summary of Features**
* Scrape any number of public Instagram accounts at once
* Scrape up to 12 images from any public Instagram account
* Randomise all scraped images to display in a continuous html slide show within a browser
* Scrape photo caption, number of likes, number of comments & posting date
* Can be split between server and client or run on just the client

**The documentation assumes using a Raspberry Pi as a server, and another Raspberry Pi as a client.**
<html><hr></hr><html>
##Using the RadioPi Code
**If you have not set up the ServerPi Code, do this first then set up the RadioPi Code!**

###**Hardware Required**
* Raspberry Pi 3 Model B +
* Keyboard and Mouse (for input)
* Monitor (for visual output - see what you are doing)
* 2 x Micro USB (5 Volts) to power Pi and 7" screen
* SD card (8GB or bigger)
* Makibes 7" 1024x600 resolution HDMI screen

This wiki assumes running Raspberry Pi 3 B+ with a fresh install of Raspbian Jessie. Please see Raspberry Pi website for instructions on this: https://www.raspberrypi.org/help/quick-start-guide/

Upon booting your Pi, connect it to a suitable WiFi network that is the same as your ServerPi.

Run the Raspberry Pi configuration. Enable SSH connections in Advanced Options and rename the hostname of your Pi to 'RadioPi'.

	sudo raspi-config

Install SAMBA (enables connection to Pi over a network using hostnames - Bonjour Service)

	sudo apt-get install libnss-mdns samba
Edit the SAMBA config file:

	sudo nano /etc/samba/smb.conf
Find where it says "workgroup = WORKGROUP" and add this line below:

	NetBIOS name = RadioPi
Now, restart your Raspberrry Pi:

	sudo reboot

Update your Pi:

	sudo apt-get update
Upgrade your Pi:

	sudo apt-get upgrade

Install Apache web server:

	sudo apt-get install apache2

Install CRON:

	sudo apt-get install gnome-schedule

Install PHP:

	apt-get install php5-cli

Install Xdotool:

	apt-get install xdotool

Install Rsync:

	apt-get install rsync

Install Xserver:

	apt-get install x11-xserver-utils

Firstly, we can get the easy stuff out the way. We will be displaying a full screen web browser on our Pi screen so it is worth making sure our screensaver doesn't come on and that the screen is always active.

Enter the terminal and type: 

	sudo nano ~/.xinitrc 

Within this file you should enter these commands:

	xset s off     #don't activate screensaver
	xset -dpms     #disable DPMS (Energy Star) features
	xset s noblank     #don't blank the video display
	exec /etc/alternatives/x-session-manager     #start lxde
Source: *http://raspberrypi.stackexchange.com/questions/752/how-do-i-prevent-the-screen-from-going-blank*

Save pressing ctrl+x then press 'y' key. 

Next we want to ensure our 7" screen works with our Pi 3. (If you have already connected your screen and it is working - skip this step!)

navigate to the config.txt file:

	sudo nano /boot/config.txt
At the bottom of this file add in the following (ensure you know the resolution of your display and edit the *hdmi_cvt* appropriately, e.g. *hdmi_cvt 800 600 60 0 0 0* for screen with resolution 800x600.

	dtparam=audio=on
	max_usb_current=1
	hdmi_group=2
	hdmi_mode=1
	hdmi_mode=87
	hdmi_cvt 1024 600 60 6 0 0 0 

Navigate to the following directory:

	cd /var/www/html/
Add in the following files:

	receive.php
	display.php
Create a directory named *saved/*

	sudo mkdir saved

Next we want to set up our rsync application that will pull images from the ServerPi. Our first step is to generate an ssh key to enable password-free transmission. 

	sudo ssh-keygen -q
Hit 'y' when prompted, do not password protect the file and save to */home/pi/.ssh* directory

Once generated, navigate to the public key of the *.ssh* folder:

	sudo cd .ssh/id_rsa.pub
Copy the contents of this file and transfer safely to this directory on your ServerPi:

	/home/pi/.ssh/authorized_keys

Paste in the public key of the RadioPi (see ServerPi instructions for this)

Now we can set up a CRON job to sync the *pictures/* folder automatically. Open CRON job list:

	crontab -e
Scroll down and add in the following job that will run on the 10th minute of every hour. For different timings and how to do this please visit: 
http://code.tutsplus.com/tutorials/scheduling-tasks-with-cron-jobs--net-8800

	10 * * * * sudo rsync -a pi@serverpi.local/var/www/html/pictures/ /var/www/html/pictures/

You will be prompted for the password for user pi which is the standard *raspberry*. It should only ask you for this once. This will now pull the contents of *pictures/* on the ServerPi to the directory */var/www/html/pictures/* on the RadioPi.

Next, we want to automate the *receive.php* file. We will set this to run on the 12th minute of every hour. Add in another cron job underneath the rsync job:

	12 * * * * sudo php -f receive.php

This will now populate our *saved/* folder with all the images and JSON from ServerPi *pictures/*. We can now add the job to automate running *display.php* to run on the 13th minute of every hour.

	13 * * * * sudo php -f display.php

This will now create our *index.html* page and it should be in the directory of */var/www/html/* which means it will automatically be opened by our web server. 

Place the *browser.sh* file on the desktop under the user pi. We can now create a CRON job to run it automatically. Enter this to add it as a job. This file will run every minute. This ensures the browser loads up within at least a minute if it crashes.

	* * * * * ./home/pi/desktop/browser.sh

We can now restart the RadioPi:

	sudo reboot
Upon reaching the desktop, the RadioPi should now display a web browser in full screen mode with the images dragged from the ServerPi (assuming they have been synced at least once). 

<html><hr></hr><html>
##Using the ServerPi Code

###**Hardware Required**
* Raspberry Pi 3 Model B +
* Keyboard and Mouse (for input)
* Monitor (for visual output - see what you are doing)
* Micro USB (5 Volts) to power Pi
* SD card (8GB or bigger)

This wiki assumes running Raspberry Pi 3 B+ with a fresh install of Raspbian Jessie. Please see Raspberry Pi website for instructions on this: https://www.raspberrypi.org/help/quick-start-guide/

Upon booting your Pi, connect it to a suitable WiFi network.

Run the Raspberry Pi configuration. Enable SSH connections in Advanced Options and rename the hostname of your Pi to 'ServerPi'.

	sudo raspi-config

Install SAMBA (enables connection to Pi over a network using hostnames - Bonjour Service)

	sudo apt-get install libnss-mdns samba
Edit the SAMBA config file:

	sudo nano /etc/samba/smb.conf
Find where it says "workgroup = WORKGROUP" and add this line below:

	NetBIOS name = ServerPi
Now, restart your Raspberrry Pi:

	sudo reboot

Generate an .ssh key for your Pi so it can be connected to easily from the RadioPi later on.

	sudo ssh-keygen -q
Hit 'y' when prompted, do not password protect the file and save to */home/pi/.ssh* directory

Once you have generated a public ssh key on the RadioPi you should create a file (if it doesn't already exist) called authorized_keys in the *.ssh* directory.

	sudo nano authorized_keys          #paste copied RadioPi public key here and save.

Update your Pi:

	sudo apt-get update
Upgrade your Pi:

	sudo apt-get upgrade

Install Apache web server:

	sudo apt-get install apache2

Install CRON:

	sudo apt-get install gnome-schedule

Install PHP:

	apt-get install php5-cli

Open scraper.php and enter the public Instagram accounts you wish to scrape into the $accounts_for_scraping array:

	sudo nano scraper.php 
	$accounts_for_scraping = array('example_account','example_account2');

The files and their directories required on the server are as follows:

	/var/www/html/scraper.php

The folders required on the server are as follows:

	sudo mkdir /var/www/html/pictures/ 

Create a new CRON job by executing:

	sudo crontab -e 
Within the open document, enter this line at the bottom:

	5 * * * * php -f /var/www/html/scraper.php     #Run scraper.php at 5 past every hour 
For further information on scheduling, visit: http://code.tutsplus.com/tutorials/scheduling-tasks-with-cron-jobs--net-8800

Add another line in the cron list that deletes the contents of *pictures/* just before it updates:

	4 * * * * sudo rm -r * /var/www/html/pictures/

This will ensure *scraper.php* can populate the folder with new images when it is run again.

Once scrape.php has run, it should populate the *pictures/* folder so that it contains folders named after the accounts you scraped. Each subsequent folder will contain the latest 12 images of that account with the naming structure of *example_account_1.jpeg* (with numbering 1-12). There will also be a JSON in the folder which will be named after the account scraped *example_account.JSON*. 

The server setup is now complete. It will clear the *pictures/* folder before populating it with Instagram pictures and picture JSON at 5 minutes past every hour.  Now go to RadioPiCode wiki page to set up Raspberry Pi client. 
