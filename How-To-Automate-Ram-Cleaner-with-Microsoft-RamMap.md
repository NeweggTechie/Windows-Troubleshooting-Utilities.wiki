* Download RamMap from [here](https://live.sysinternals.com/RAMMap.exe)
* Put it in a folder anywhere, %appdata% is the location I have mine but a folder in C:\ will work to
* Put Clean_Ram_Template.bat in the same folder, you can download it [here](https://github.com/NeweggTechie/Windows-Troubleshooting-Utilities/releases/download/RamMap-Template/Clean_Ram_Template.BAT)
*Put Start_RamClean.bat in a folder, can be the same one as the RamMap but doenst matter, you can download it [here](https://github.com/NeweggTechie/Windows-Troubleshooting-Utilities/releases/download/RamMap-Template/Start_RamClean.bat)
* Open up Task Scheduler in Windows, on the Right side, click "Create Task"
* In the General Tab
1. Choose a name like "Ram Cleaner" 
2. Press "Run with highest Privileges" - this is to stop it asking for admin permissions with the pop up prompt.
* In the Triggers Tab, press new
1. Begin Task - On Schedule
2. In settings - Check Daily. Set to Recur every: 1 day(s)
3. In Advanced settings - Repeat task every: x Hours - dropdown max's at 1 but you can type in longer durations.
4. Set For a duration of: to Indefinitely, Press OK
* In the Actions Tab, press new
1. Set Action: Start a program
2. In settings - Press Browse beside Program/Script, find your Start_RamClean.bat file and select it, Press OK
* Leave the Conditions & Settings tabs on default, Press OK