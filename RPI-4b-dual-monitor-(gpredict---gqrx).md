`tvservice -l`   
this is to list all connected monitor or tv to the hdmi 0 and 1 port

for example:   
`pi@raspberrypi:~ $ tvservice -l`  
`2 attached device(s), display ID's are : `   
`Display Number 2, type HDMI 0`   
`Display Number 7, type HDMI 1`   
display number 2 is the id of the first monitor connected near the usb-c, 7 is the id of the second monitor connected to HDMI 1 (2nd port)

To find the EDID name for a specific display ID   
`tvservice -v <id> -n`   
<id> is mentioned above   

For example:   
`pi@raspberrypi:~ $ tvservice -v 2 -n`   
`device_name=SAM-SyncMaster`   
`pi@raspberrypi:~ $ tvservice -v 7 -n`
`device_name=NEX-96VD`   

Configure /boot/config.txt so that every time pi4 detects this EDID name, it knows what settings they should be   
   
