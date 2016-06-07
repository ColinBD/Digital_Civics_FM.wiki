# Purpose of the radioPi code

This code should be placed onto the Pi housed with the radio. Its job is to look for user interactions with the front panel of the radio and play/display the media files as appropriate. Additionally it should eject or retract the screen as appropriate.

![](https://github.com/ColinBD/Digital_Civics_FM/blob/master/pics/displayPanel2.jpg) 

When the play button is pressed the code checks what stream is currently selected then plays/displays the appropriate media. 

The stop button stops any audio that is currently playing.

# physicalInputs.py

Our method for monitoring the GPIO pin activity involves using the physicalInputs.py python script which sets up an infinite loop and keeps checking the pin states. The file is started as soon as the Pi is switched on by modifying the Pis crontab file to start the script physicalInputs.py at start-up. When a user changes the stream selection knob the script identifies this change and updates a variable which holds the currently selected stream. Also an audio file plays to feed back to the user that the current selection is. Additionally when the instagram stream is selected the screen is ejected automatically, and when the user switches away from this stream the screen is automatically retracted.

## selector knob

![](https://github.com/ColinBD/Digital_Civics_FM/blob/master/pics/backOfPot.jpg)

## buttons

![](https://github.com/ColinBD/Digital_Civics_FM/blob/master/pics/internals2.jpg)

- play
- stop
- eject
