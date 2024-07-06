## Preshow

### Install Voctommix and things to the boxes.  

1. number of boxes is determined by number of rooms.  which is driven by the conference schedule: https://www.pyohio.org/2024/program/schedule/  4 rooms: Orchid Ballroom West, Orchid Ballroom East, Calypso, Cattleya
1. Create Ansible inventory for the 4 boxes: hostnames cnt1 cnt5 cnt? cnt? https://github.com/CarlFK/video-stack-bin-chicken/tree/master/inventory  decide what boxes will go in what room, what static IP...
1. and 4 opsis boxes. (coming soon)
1. image the mixer boxes:   https://github.com/CarlFK/veyepar/wiki/System-Stack#how-to-do-next using the 2nd way: hook late_command.sh
1. Opsis boxes have a rpi4 to bridge the Opsis FPGA Hdmi2usb.tv board to a network (a single cable running to the mixer box)
1. on a work box (my laptop) dl/burn RaspiOS-lite image, set user/pw and ssh keys: https://github.com/CarlFK/video-stack-bin-chicken/tree/master/scripts/setup/sbc/rpi  (or maybe we just image the SD that worked for NorthBay Python last week and go with that.  yes, that.)

