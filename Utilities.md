# General fixes and utilities for windows (file attached to this message)
Includes sfc , dism , chkdsk , a debloater , internet related fixes , boot to bios , win 10 desktop right click menu on win 11 disk management and hevc image extension download
Simply double click to launch, accept admin prompt and then select the option via number keys that you want to select.
Can be downloaded from the releases or [this link](https://github.com/NeweggTechie/Windows-Troubleshooting/releases/download/Utilities/Windows.Utilities.and.Fixes.V9.bat).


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

# Make a windows bootable usb install flash drive using an android phone (Thanks to [~𝕽𝖊𝖔𝖗𝖝𝖎𝖘𝖙~ on discord](~𝕽𝖊𝖔𝖗𝖝𝖎𝖘𝖙~#0785) for the guide)

# Nice tool for finding windows registration key
https://www.magicaljellybean.com/keyfinder/

# Windows Subsystem For Android build with google play services
MAKING A NEW BUILD AND HENCE DOWNLOAD LINK HAS BEEN REMOVED
Download and extract the folder inside to any location and follow the install instructions below


Change Drive:\ to location of the wsa folder and run the in admin powershell. 

`Add-AppxPackage -Register Drive:\WSA\AppxManifest.xml`

Remember to disable share diagnostic data

Make sure previous install of windows subsystem for android is uninstalled and that developer mode is enabled in Settings app->Privacy and security->For developers

Also ensure that you have Virtual Machine Platform enabled in the "Turn windows features on or off" app

## For trouble with signing into the play store follow these steps
-Download platform tools from https://developer.android.com/studio/releases/platform-tools  
-Extract to any location and open command prompt in that directory (use cd drive:\path\folder-name  
-Start WSA by clicking the button next to files in the wsa app and enable developer mode in wsa app  
-Copy the IP address that it shows just under the developer mode toggle  
-Now go to the command prompt and type in adb connect and the ip address that you just copied (command will look something like adb connect 127.0.0.1:58526)  
-Type in adb shell and hit enter  
-Type in su and hit enter  
-Type in setenforce 0 and hit enter  
-Restart WSA (or ur pc) and try again  
