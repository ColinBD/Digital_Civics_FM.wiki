ServerPi code info to go here

- configuration
 - set-up and dependencies
 - scheduling events using the crontab file
- choosing a special interest topic
- choosing a new twitter stream to follow

# Set-up

Central to the tasks performed by this Pi is the CRON file. This was modified to run a set of scripts at regular intervals (every 10 minutes). These scripts scrape social media, produce audio and image files, and send these files to RadioPi so the user always has the most up-to-date social media to hear and see. To edit the CRON file type the following into the command line:

    crontab -e

This CRON file scrapes twitter by running the scrapeTwitter.py and scrapeSpecialInterest.py scripts every 10 minutes.
- scrapeTwitter.py calls a file twythonTool.py which collects tweets featuring the account @uniofnewcastle
- scrapeSpecialInterest.py calls a file called twythonSpecialInterestTool.py which collects tweets featuring the hashtag #breastfeeding. 
- Before the text is returned it is parsed to clean it up for the text to speech conversion process that follows. For example urls are removed, hashtag symbols are replaced with the words 'hash tag' etc.
- The text is written into XML files.

scrapeTwitter.py and scrapeSpecialInterest.py then call the text to speech conversion script txt2wav.py. This takes the XML file and outputs and audio file of the same name. This process relies on the CereProc Python library which was used under an academic license. For more information on CereProc visit https://www.cereproc.com/en/products/academic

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