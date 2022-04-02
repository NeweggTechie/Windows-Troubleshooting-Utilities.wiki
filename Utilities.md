# General fixes and utilities for windows (file attached to this message)
Includes sfc , dism , chkdsk , a debloater , internet related fixes , boot to bios , win 10 desktop right click menu on win 11 disk management and hevc image extension download
Simply double click to launch, accept admin prompt and then select the option via number keys that you want to select.
Can be downloaded from the releases or [this link](https://github.com/NeweggTechie/Windows-Troubleshooting/releases/download/Utilities/Windows.Utilities.and.Fixes.V11.bat).



# How to update just about anything on your PC
I have a guide at https://github.com/NeweggTechie/Update-Drivers-Firmware.
Alternatively, use [this batch file](https://github.com/NeweggTechie/Update-Drivers-Firmware/releases/download/Script/Driver.Update.and.Install.V5.bat)



# Windows Download links

## Windows 10 download link
https://www.microsoft.com/en-in/software-download/windows10

## Windows 11 download link
https://www.microsoft.com/software-download/windows11



# Ram cleaner script using microsofts Rammap app
Download rammap from [here](https://live.sysinternals.com/RAMMap.exe) and paste it to your c drive (C:\). NOT IN ANY FOLDER, directly the c drive.
Download the batch script from [here](https://github.com/NeweggTechie/Windows-Troubleshooting/releases/download/rammap/Rammap.bat) and run whenever necessary. (this file can be run from any location)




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




# Make a windows bootable usb install flash drive using an android phone (Thanks to [~𝕽𝖊𝖔𝖗𝖝𝖎𝖘𝖙~ on discord](https://discordapp.com/users/913267599779971133) for the guide) 

## You will need an OTG capable flash drive or use an OTG adapter with a regular USB Flash drive with at least 8gb storage. 


## STEP 1: Download Ventoy through the Play Store 

![1](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/1.jpeg) 


## STEP 2: Insert USB Flash Drive into Phone.  

## STEP 3: Go to your phone's storage settings and tap advanced. 

![2](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/2.jpeg)

## STEP 4: Tap on the USB Flash Drive option. 

![3](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/3.jpeg)

## STEP 4: Tap Format then tap Format USB drive. (!!This will DELETE ALL DATA on the USB flash drive!!) 

![4](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/4.jpeg) 

![5](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/5.jpeg) 

![6](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/6.jpeg) 


## STEP 5: Tap Done when the USB Flash Drive has finished formatting. 


## STEP 6: Open Ventoy app and tap OK to allow access to the USB Flash Drive. The name of the USB Flash Drive should be under USB Information at the top. 

![7](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/7.jpeg) 

![8](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/8.jpeg) 


## STEP 7: Tap Install then tap OK. This makes your USB Flash Drive Bootable as well as let's you select which OS you want to boot into if putting more than 1 OS on the USB Flash Drive. 

![9](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/9.jpeg) 

![10](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/10.jpeg) 

![11](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/11.jpeg) 


## STEP 8: Tap the overlapping rectangles on the toolbar then tap the + button and search for the .iso file you want to put onto the USB Flash Drive. 

![12](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/12.jpeg) 

![13](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/13.jpeg) 


## STEP 9: Tap on the .iso file to start copying it to your USB Flash Drive. (This will start as soon as you tap the file) 

![14](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/14.jpeg) 

![15](https://github.com/NeweggTechie/Windows-Troubleshooting/blob/main/15.jpeg) 


## STEP 10: When Ventoy is finished copying the files over you can remove the USB Flash Drive. You now have a Bootable USB Flash Drive to install an Operating System on your PC! 
