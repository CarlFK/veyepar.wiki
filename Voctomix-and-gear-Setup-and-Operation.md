## Preshow

### Install Voctommix and things to the boxes.  

1. number of boxes is determined by number of rooms.  which is driven by the conference schedule: https://www.pyohio.org/2024/program/schedule/  4 rooms: Orchid Ballroom West, Orchid Ballroom East, Calypso, Cattleya
1. Create Ansible inventory for the 4 boxes: hostnames cnt1 cnt5 cnt? cnt? https://github.com/CarlFK/video-stack-bin-chicken/tree/master/inventory  decide what boxes will go in what room, what static IP...
1. and 4 opsis boxes. (coming soon)
1. image the mixer boxes:   https://github.com/CarlFK/veyepar/wiki/System-Stack#how-to-do-next using the 2nd way: hook late_command.sh
1. Opsis boxes have a RPi4 to bridge the Opsis FPGA Hdmi2usb.tv board to a network (a single cable running to the mixer box) To make things easy to remember: The RPi's IP is the mixer's IP+1.  so for mixer 192.168.1.50 the RPi gets assigned  192.168.1.51.
1. on a work box (my laptop) dl/burn RaspiOS-lite image, set user/pw and ssh keys: https://github.com/CarlFK/video-stack-bin-chicken/tree/master/scripts/setup/sbc/rpi  (or maybe we just image the SD that worked for NorthBay Python last week and go with that.  yes, that.)
1. Presenter test station: a small laptop on top of an Opsis (no pi) that the presenter should try out before their talk.   It shows what the Opsis is receiving from the presenter's laptop. If they can't get it to work here, they won't be able to in a talk room either.   laptop is setup with https://salsa.debian.org/debconf-video-team/ansible/-/tree/master/roles/test-station 


* [ _ ] Set up the transfer disk (needs a disk label and some dirs): https://github.com/CarlFK/video-stack-bin-chicken/tree/master/scripts/setup/xfer

Use the transfer disk when there are breaks and at the of the day.

* [ _ ] Copy video files to usb disk:
* [ _ ] Plug in disk
* [ _ ] pmount /dev/disk/by-label/xfer xfer
* [ _ ] videoteam-copy-recordings.sh (vide TAB c Tab sh - should Tab complete the command.)
* [ _ ] expect it to take 5 min or so for a few hours of content.
* [ _ ] pumount xfer
* [ _ ] Unplug and off to next machine.  
* [ _ ] or use lots of disks, each room has its own subdir name, so it doesn't really matter what disk(s) are used to transfer as long as the dir structure is not lost.
