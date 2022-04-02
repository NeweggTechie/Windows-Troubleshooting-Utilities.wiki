MAKING A NEW BUILD AND HENCE DOWNLOAD LINK HAS BEEN REMOVED
## Download and extract the folder inside to any location and follow the install instructions below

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
