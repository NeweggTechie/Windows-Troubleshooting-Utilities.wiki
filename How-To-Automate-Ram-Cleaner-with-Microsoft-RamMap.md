NEEDS AN UPDATE FORGIVE THE MESSINES 
* Put Clean_Ram.bat in any folder, download [here](https://github.com/NeweggTechie/Windows-Troubleshooting-Utilities/releases/download/RamMap-Template/Clean_Ram.bat)
* Put Start_RamClean.bat in a folder, can be the same one as the one with Clean_Ram.bat but doesnt matter, you can download it [here](https://github.com/NeweggTechie/Windows-Troubleshooting-Utilities/releases/download/RamMap-Template/Start_RamClean.bat)

~~* Right click on the Start_RamClean.bat file and click edit. Put in the location of the Clean_Ram.bat file instead of the part that says "C:\FILE DIRECTORY HERE"~~
* Open up Task Scheduler in Windows, on the Right side, click "Create Task"
* In the General Tab
1. Choose a name like "Ram Cleaner" 
2. Press "Run with highest Privileges" - this is to stop it asking for admin permissions with the pop up prompt.
3. Click Hidden so there is no bat window that launches (would cause an alt tab if in fullscreen)
* In the Triggers Tab, press new
1. Begin Task - On Schedule
2. In settings - Check Daily. Set to Recur every: 1 day(s)
3. In Advanced settings - Repeat task every: x Hours - dropdown max's at 1 but you can type in longer durations.
4. Set For a duration of: to Indefinitely, Press OK
* In the Actions Tab, press new
1. Set Action: Start a program
2. In settings - Press Browse beside Program/Script, find your Start_RamClean.bat file and select it, Press OK
* Leave the Conditions & Settings tabs on default, Press OK