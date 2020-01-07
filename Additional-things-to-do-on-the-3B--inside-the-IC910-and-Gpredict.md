#### Writing updated time on the RTC clock

    sudo timedatectl set-ntp true //wait for couple of second to sync ntp time
    sudo hwclock -r
    sudo hwclock -w
    sudo timedatectl set-ntp false

#### Install Socat   

    sudo apt-get socat

#### Example usage of socat  

    sudo socat pty,link=/dev/ttyTCP0,ignoreeof,user=pi,group=dialout,mode=777,raw,echo=0 tcp:10.10.0.211:23 &
_The above creates a virtual serial port /dev/ttyTCP0_

#### Steps on how to auto start socat to create a virtual port named /dev/ttyESP0   

    sudo nano /etc/xdg/lxsession/LXDE-pi/autostart

    @lxpanel --profile LXDE-pi
    @pcmanfm --desktop --profile LXDE-pi
    @xscreensaver -no-splash
    @gpredict
    @/home/pi/autorigctld.sh
    @/home/pi/autorotctld.sh
    point-rpi
===========================

    sudo nano /home/pi/autorigctld.sh   

    #!/bin/bash
    rigctld -r /dev/ttyUSB0 -s 19200 -m 344 -t 4532 &
===========================

    sudo nano /home/pi/autorotctld.sh (note of the 5 seconds delay for each)

    #!/bin/bash
    sleep 5 && sudo socat pty,link=/dev/ttyESP0,ignoreeof,user=pi,group=dialout,mode=777,raw,echo=0,unlink-close=0 tcp:192.168.1.51:23,forever &
    sleep 5 && rotctld -m 202 -r /dev/ttyESP0 -s 9600 -C timeout=500 -vvv

===========================

## Gpredict
1. Create a rotator module   
Name: ESP-LINK   
Host: localhost   
Port: 4533   
Min az: 0 Max az: 360    
Min el: 0 Max el: 90  

2. Create a radio module (if you haven't done this yet)  
Name: IC910H  
Host: localhost  
Port: 4532  
Radio type: IC-910 *you can only see this option if you modified, build from source the rigcontrol repo  
PTT status: None  
VFO Up/Down: Not applicable  
LO down: 0 Lo up: 0  
Signalling AOS LOS both unchecked  