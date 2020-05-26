# Issues and solutions:   

## Foxtelem can't find Java:   
check first   
`$ java -version`   

// if java is not installed   
`$ sudo apt install default-jre`   

// Foxtelem failed to load module "canberra-gtk-module"   
`$ sudo apt install libcanberra-gtk-module libcanberra-gtk3-module`   

## How to auto start rigctld, socat, rotctld in just one script   

//  Create a script named autorun.sh   

`$ nano autorun.sh`   

`#!/bin/bash`   
`sudo socat PTY,link=/dev/ttyESP0,raw,echo=0,ignoreeof,user=ubuntu,group=dialout,mode=777 PTY,link=/dev/ttyVA00,raw,echo=0,ignoreeof,user=ubuntu,group=dialout,mode=777 &`   
`sleep 2;`   
`sudo socat open:/dev/ttyVA00,ignoreeof,user=ubuntu,group=dialout,mode=777,raw,echo=0 tcp:192.168.1.52:23,ignoreeof,forever,keepalive,keepidle=10,keepintvl=10,keepcnt=4 &`      
`sleep 2;`   
`sudo rigctld -m 344 -r /dev/ttyUSB0 -t 4532 -s 19200 &`   
`sleep 1;`   
`sudo rotctld -m 202 -r /dev/ttyESP0 -t 4533 -s 9600 -C timeout=500 &`   


// then save   

// make the script executable by issueing   
`chmod +x autorun.sh`   

`$ sudo crontab -e`   

// put at the bottom   

@reboot /home/ubuntu/autorun.sh   

## how to install psensor (check temp and fan speed)   
`$ sudo apt install psensor`   

// Go to Preferences->Startup and the check Launch on session startup to start Psensor at each boot.   


## auto run pacmd virtual audio source   

`$ sudo apt install pavucontrol`   

// then edit default.pa in   

`$ sudo nano /etc/pulse/default.pa`   

// add at the bottom   
`load-module module-virtual-source`   

// in pavucontrol   
make sure you select where this virtual source will get his source.   

## To check imac model name on ubuntu:   
`$ sudo dmidecode | grep "Product Name"`   

## To set certain sound card to be always on default, first run   

`$ alsamixeredit`   
// Press F6 to know what is the number of your preferred sound card,
take note of that number (usually 0 1 2 3)   

//Then edit alsa.conf   
`$ sudo nano /usr/share/alsa/alsa.conf`   

`defaults.ctl.card 0`   
`defaults.pcm.card 0`

Change both to 1 (if your preferred soundcard has number 1 indicated from alsamixer)   

## How to install wine:   
http://ubuntuhandbook.org/index.php/2020/01/install-wine-5-0-stable-ubuntu-18-04-19-10/   
## Uninstall a program installed with Wine  
$ wine uninstaller  
// and select which one you need to remove  

## How to install UISS 5.4.2 using wine     
First, download the .exe from the creator's website. http://users.belgacom.net/hamradio/uissdownload.htm    
`wine uninstaller`   - this will open a dialog where you could see all installed wine application, we need to install uiss from here so that we can see the log error from a terminal.    
Click install and locate the .exe file   

You will encounter an error, although the installation of the uiss will go through. THe error looks like this:   
`module:import_dll Library MSVBVM60.DLL (which is needed by UISS...`    

## TO SOLVE THIS: We need to install [winetricks](https://wiki.winehq.org/Winetricks) to properly download the missing .DLL    
`cd "${HOME}/Downloads"`    
`wget  https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks`    
`chmod +x winetricks`    
`sh winetricks vb6run`   

Then try to reinstall again UISS. 
