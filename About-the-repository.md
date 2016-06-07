This repository contains the code that provides the modified radio with its functionality.

# Environment 

Two Raspberry Pi 3 computers are used for this project:
- One is housed within the modified radio, it looks for user interactions and plays media files as appropriate. 
- The second Pi can be located independently. Its job is to run python scripts at regular intervals (e.g. every 10 minutes) that scrape social media, prepare the output audio and image files and then send them to the Pi within the radio.
 
The majority of the code is written in python, however some php code is used.

# Folders

As two Raspberry Pi computers are used for this project it was considered logical that the repository should be organised into two folders, with one containing the code for the serverPi and one for radioPi.