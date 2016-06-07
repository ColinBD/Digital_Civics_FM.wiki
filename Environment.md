Two Raspberry Pi 3 computers are used for this project:
- One is housed within the modified radio, it looks for user interactions and plays media files as appropriate. 
- The second Pi can be located independently. Its job is to run python scripts at regular intervals (e.g. every 10 minutes) that scrape social media, prepare the output audio and image files and then send them to the Pi within the radio.
 
The majority of the code is written in python, however some php code is used.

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

# Hardware Required for serverPi

Raspberry Pi 3 Model B +
Keyboard and Mouse (for input)
Monitor (for visual output - see what you are doing)
2 x Micro USB (5 Volts) to power Pi and 7" screen
SD card (8GB or bigger)
Makibes 7" 1024x600 resolution HDMI screen
for radioPi

# Hardware required for radioPi
Raspberry Pi 3 Model B +
Keyboard and Mouse (for input)
Monitor (for visual output - see what you are doing)
Micro USB (5 Volts) to power Pi
SD card (8GB or bigger)

# Folders

As two Raspberry Pi computers are used for this project it was considered logical that the repository should be organised into two folders, with one containing the code for the serverPi and one for radioPi.