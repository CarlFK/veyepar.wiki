A. Supplied by Venue:
1. Furniture:
 * [ _ ] Podium and small table (front of room, where the presenter will stand and give their talk.)
 * [ _ ] Classroom table and 2 chairs (middle or back of room.) - "Recording Desk"
 
2. Electrical:
 * [ _ ] power and power strip to small table (for presenter's laptop and recording gear: Opsis and LCD)
 * [ _ ] power and power strip on classroom table (Recording Desk) - camera and video mixer.

3. AV:
 * [ _ ] hdmi for projector at small table 
 * [ _ ] XLR at classroom table - provides audio to record.

If these things don't exit, work it out with conference crew and maybe venue.  Careful not to ask for things the conference will be billed for.

B. Video recording setup:

 * [ _ ] Tripod - next to the Recording Desk so you can reach it when sitting at the desk.  Don't spend more than 5 min trying to figure out the best place for it or you will go mad and run out of time.

About my tripods - they look nice but are a bit fragile: you can mess up the leg latches if you twist the leg when it isn't latched.  So, do this:
 *  only operate lower leg latches when uppers are latched. If the upper is unlatched and you operate the lower, the upper leg that should be firm is loose and can twist inside the upper latch and get jammed requiring the latch to be somewhat dissembled.  
 *  Unlatch lower first, latch lower last.
 *  to extend legs: unlatch lower, then upper.  Pull legs out.  Latch upper, then lower. 

Camera:
 * [ _ ]   open case when tripod is ready. Remove from case, put on tripod.  (tripod shoe should be on camera.)
  (Don't put the Camera on a table or anything other than the tripod. If the tripod isn't ready, leave the camera in the case.  Same when breaking down: have the case open and ready before you take the camera off the tripod.)

 * [ _ ] House XLR to input 1 (top) - switch on front: Line (not mic.) 
 * [ _ ] Or, if House XLR is broken: hand held mic xlr to input 1 - switch: mic.  put mic near a loud speaker and pray.
 * [ _ ] Behind view finder display flap: CH1 SELECT: Input 1 (middle) CH2: Internal (top) (this uses camera mic for input 2. poor quality, but dependable.)  * [ _ ] back of camera, behind rubber flap: hdmi to hdmi Black Magic card in video mixer pc (if using a thin magic cable, camera is source, black magic card is "display."  (aka sink.)  
 * [ _ ] camera power: camera - battery clip, little wire, barrel plug, battery charger, figure 8 power cord, power strip.   
 * [ _ ] secure HDMI and audio cables to hand strap with velcro. 
 
 camera audio settings - side of body behind lcd flap
 * [ _ ] Ch1 Select: Input 1 - (house audio) - (Left)
 * [ _ ] Ch2 Select: Input 2 - (back up mic on stand by loud speaker) (Right)
 * [ _ ] Input 1/2 Mic power: off/off (phantom power, not needed.)
 * [ _ ] both gain to 8 (little thumb wheels behind clear plastic, near bottom edge.) 
 * [ _ ] plug in head phones to camera (back of camera, behind flap, next to hdmi)
  
 * [ _ ] turn on camera, don't bother setting date/time.
 * [ _ ] clap - you should see the lower VU meter, if you clap loud enough, it should get into the red. 
 * [ _ ] If house audio is live, have them say hello to you over the PA system.  "Hello James!"
 * [ _ ] 


Extra cables go on floor under tripod. 

Put desktop video mixer pc on floor near tripod, on side, air vents up.
  Extension cord from wall or whatever to power strip.
  Mouse keyboard on table, plug in usb.


LCD monitor for mixer:
  un box, 
  assemble stand
  put foam back in box
  power to power strip
  hdmi to video mixer PC
  move headphones from camera to pc

Power on video mixer pc
  when booted, click Lucky Cat to launch Voctomix gui

Sound check #2 
 left is working
levels are orange or a little red – hitting the top is bad.

50’ Ethernet cable from video mixer pc rj-45 to front of room.


2. Podium hdmi2usb capture:

Extension cord from wall to power strip, power strip on small table near podium.

Unbox hdmi2usb Opsis box.
 
  the 4 hdmi port names/locations:  output 0, output 1, input 0, input 1, USB (and then 2 Display Ports that are not enabled)
  note: on power up, output 1 will send a test pattern.  Use this to verify projector the Opsis can make the Projector display something.  If this step fails, hooking up a laptop will not help.  The Opsis constructs a 720p DVI video signal to send to both Output 0 and 1.  If the projector has a problem with that signal, add an HDMI scaler to convert 720p to 1080i or p or whatever the projector is happy with.  

  note: input0 and 1 – cable end to use here is marked “TV” or "Display", the other end (somewhere else) labelled "source" 

note: due to a design flaw, normal cables only work about 1/2 the time, so don't bother.  The directional cables work around the design flaw.  Something about not needing signal conditioning if the cable is short, turned out to be a bad idea.

plug cables into ports:
  
    output 0 (far side) to venue projector cable 
    output 1 (next to 0) short hdmi  - to confidence monitor 

Use “magic cable”  (thin, ends labelled “source” and “TV”)
plug end labelled “TV” into input 1, other end (source) lay on podium for presenter's laptop.

Ethernet cable to SBC (single board computer) rjj-45 port 
(the other end should be plugged into video mixer in back of room)
  test pattern on LCD should go away, replaced with black (or purple?)

mount hdmi2usb box on back of confidence monitor vesa mounts. 

Plug in presenter's laptop
   confirm presenter's laptop output on:
     1 confidence monitor
     1 projector screen
     1 Gabber feed on video miser (voctogui) screen

secure Ethernet and other cables (tape where needed)
