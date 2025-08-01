The system records 2 tracks: L/R but really it is 2 mono tracks:  PA system and camera mic.

The camera mic is generally poor quality, typically the presenter's voice is drowned out by ambient noise. 

The PA system is generally good quality, except when it isn't.  Like when it is off, non existent, hooked up wrong, gain too high causing clipping, janky equipment. 

The system defaults to dropping the camera audio and using the PA for both L/R of the final video.  This can be overridden when there are problems.

The system generates images that represent the audio. 

One column of pixels for each second of audio.  60 seconds=60 pixels wide, 60x30= 1800.  

the grey is RMS, the white dot is peek.   

Examples:
***
Good:

<img width="205" height="179" alt="image" src="https://github.com/user-attachments/assets/c38e26c9-5fee-4a13-8348-e5d501c0d0c7" />

***
Good, but a git on the quiet side:

<img width="205" height="179" alt="image" src="https://github.com/user-attachments/assets/f4c1ae28-66b8-4e39-b872-e4001954604c" />

***
the dip is 60 seconds of dead air - the presenter was not saying anything, likely something is wrong.  Worth considering removing so 100's or 1000's of viewers don't all need to spend the time.

<img width="205" height="179" alt="image" src="https://github.com/user-attachments/assets/87565f0f-e6ea-499d-857b-06e32d9cd079" />

***
Audio dropped out.  Mic batteries died, mic turned off, mute button pressed, cable unplugged.  Generally bad.  Often the talk ended but the video continues. 

<img width="205" height="179" alt="image" src="https://github.com/user-attachments/assets/ffe7488a-8ac5-4828-b93a-574730a50355" />

***
* Camera off - the camera ingests the analog audio and feeds the recording system, so no audio.
* Camera on, PA system off.  upper is the PA system, lower is the camera mic.  If the PA system is 'off' the camera's Analog to Digital digitizes the quiet line noise, so we see some data.
* the 3rd section is when the PA system is turned on and the mic is picking up sounds, even if just the ambient noise in the room. 

<img width="372" height="172" alt="image" src="https://github.com/user-attachments/assets/30d408f2-4600-4bb6-9c3d-433a21e4c46e" />

***
Upper is PA system hum.  likely caused by ground loop, electrical interference (audio cable near a loop of 110v AC power, aliens landing on the roof) or just janky equipment.
Lower is camera mic.  

<img width="294" height="171" alt="image" src="https://github.com/user-attachments/assets/ad66d7fc-f78e-42d5-8d18-dadae8994dd2" />

