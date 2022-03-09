# General fixes and utilities for windows (file attached to this message)
Includes sfc , dism , chkdsk , a debloater , internet related fixes , boot to bios , win 10 desktop right click menu on win 11 disk management and hevc image extension download
Simply double click to launch, accept admin prompt and then select the option via number keys that you want to select.
Can be downloaded from the releases or [this link](https://github.com/NeweggTechie/Windows-Troubleshooting/releases/download/Utilities/Windows.Utilities.and.Fixes.V7.bat).


# How to update just about anything on your PC
I have a guide at https://github.com/NeweggTechie/Update-Drivers-Firmware.
Alternatively, use [this batch file](https://github.com/NeweggTechie/Update-Drivers-Firmware/releases/download/Script/Driver.Update.and.Install.V5.bat)


# Windows Download links

## Windows 10 download link
https://www.microsoft.com/en-in/software-download/windows10

## Windows 11 download link
https://www.microsoft.com/software-download/windows11



# Steps to create bootable Windows installer from Mac/Linux:
Grab latest install .iso file
Rename the install.iso to install.img
Wipe partition table of your USB using gparted (Linux) or Diskutil (Mac)
Run this command, replacing the "if" and "of" path and disk path to the ones matching your system:

     sudo dd if=/path/to/install.img of=/dev/sda bs=1M

Reboot, and the USB should show up as a bootable device 


# Nice tool for making a multi-boot usb (Multiple OS installers on a single usb drive)
https://www.ventoy.net/en/download.html  
Rufus is a great tool for flashing a single os onto a drive  
https://rufus.ie/en/

# Nice tool for finding windows registration key
https://www.magicaljellybean.com/keyfinder/
