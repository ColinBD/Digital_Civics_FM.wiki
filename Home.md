# Digital Civics FM Wiki

Welcome to the Digital Civics FM wiki 

## What is Digital Civics FM?

![](https://github.com/ColinBD/Digital_Civics_FM/blob/master/pics/radio1.jpg)

Digital Civics FM is a group project undertaken by Colin, Stuart and Helen in partial fulfilment of their Technologies for Digital Civics Module at Newcastle University. 

The project centres around a radio which has been modified to play social media streams for the user. Text is converted to audio and played out of the radio's speakers. Images are displayed on a screen which pops out of the side of the radio.

Four streams are selectable:
- Twitter stream: this scrapes all the recent twitter data featuring the @uniofnewcastle name, which is Newcastle University's official twitter feed. The tweets are read out to the user.
- Special Interest stream: this scrapes all the recent twitter data featuring the #breastfeeding hash tag. This represents a research topic of particular personal interest to the user. The tweets are read out to the user.
- Facebook stream: this scrapes all of Newcastle University's Facebook status posts. The posts are read out to the user.
- Instagram stream: this scrapes all of Newcastle UNiversity's Instagram posts and displays them on the radio's screen.

The radio also features three buttons:
- play: start playing a selected audio stream
- stop: stop audio playing
- eject: toggles the screen in or out

### Repository organisation

The project uses two raspberry Pi 3 computers and as such this code repository is organised into two folders: One folder contains the code that should run on the pi housed within the radio, whilst the other folder contains code that should run on the Pi that acts as a server.
     
