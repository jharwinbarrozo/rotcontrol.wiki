Download the firmware here:   
https://airspy.com/airspy-r2/ look at the very bottom **Firmware updates**   

https://airspy.com/downloads/airspy_fw_v1.0.0-rc10-3-g7120e77.zip Download this manually from browser and unzip

`unzip airspy_fw_v1.0.0-rc10-3-g7120e77.zip`   

### Then rename the folder to airspy_fw

`cd airspy_fw`  
`airspy_spiflash -w airspy_rom_to_ram.bin`   

### To check firmware:   
`airspy_info`   

That's it you're done!