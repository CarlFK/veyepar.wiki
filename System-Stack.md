I am part of the [TimVideos.us](https://code.timvideos.us) organization.  "We wish to develop a system where everyone has the ability to record presentations and host live remote participants across the globe."

# The Components
* [Debian Conference Video Team](https://salsa.debian.org/debconf-video-team/ansible) - Ansible playbooks, documented procedures, over a decade of experience. 
* [Wafer](https://github.com/CTPUG/wafer)  A wafer-thin web application for running small conferences.
* [Veyepar](https://github.com/CarlFK/veyepar) - Video Eyeball Processor and Review - Consumes the conference schedule, tweets the resulting video URLs and all the steps in between.
* [HDMI2USB](https://hdmi2usb.tv) - Open Hardware device used to capture the presentation. 
* [Voctomix](https://github.com/voc/voctomix) - Full-HD Software Live-Video-Mixer in python
* [Voctomix-Outcasts](https://github.com/CarlFK/voctomix-outcasts) - Custom Voctomix clients 
* [DeckLink Mini Recorder](https://www.blackmagicdesign.com/products/decklink/techspecs/W-DLK-06) closed source sdi/hdmi capture card.


# What to do first
Today the place to start is here:
https://debconf-video-team.pages.debian.net/ansible/usb_install/usb_quick_start.html
Do what that one page describes: make the usb stick, make the machine, see the test patterns.  After that, the next step depends on your goals, so more reading and talking and less doing.  spending time fighting with hardware you don't have or don't want to use isn't a good use of your time.

The state of things and how you should engage them:

We are continually hacking and would prefer you dive into the cutting edge development that isn't as rock solid as what we use in production.   This software has an extremely small user base, so it needs all the QA it can get.   That should concern you, but we do a good job of maintaining stability; both in being conservative about adding features and development, testing, packaging stable releases. 

You will want to start with test feeds, then add some input devices (camera, hdmi2usb, audio, etc) in a relaxed environment.  You will likely spend an hour or two trying things and fiddling to get things just right.   You don't want to do that while a live presentation is waiting for you.   

Get comfortable posting a video of your fish bowl, or have a friend come over and give a talk to an empty room.

Then you are ready to try 1 or 2 talks at a user group.   Don't promise anyone any results.  I am not aware of anyone doing a good job on the first try.

Chat with us: #TimVideos on freenode
(If you don't know what IRC is.. Start Here: https://wiki.pumpingstationone.org/IRC#Matrix
PS1 because I have that page handy and no one has made one for TimVideos.)



