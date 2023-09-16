### Configuration
**After changing one of these options, make sure you select SAVE**

+ Flightplan directory: select directory (browse) that you use for the flight plans, that is, where Simbrief-downloader stores the xml file
+ Filename format: choose ICAOICAO.xml if you use flight plans from Navigraph or ICAOICAO01.xml if you use Simbrief flight plans
+ Auto start: Select if you want sbRenamer to start automatically
+ Auto hide: Select if you want sbRenamer to hide in the system tray
+ Save original XML: (default True): sbRenamer will copy the xml file to the format to be very safe, uncheck to rename.
+ Log to file: select if you want a logfile. Probably needed if you find an issue
+ Log level: if logging to file is active, you can set the level

**After changing one of these options, make sure you select SAVE**

### Manual configuration 
If needed you can edit the config.ini in the directory where you installen sbRenamer

### Running
* Now "Start" the sbRenamer
As soon as a file with an xml extentions is created in "Flightplan directory" a copy of this file is created with the first 8 characters of the source, assuming the simbrief export format (ICAOICAO_YYYYMMDDHHmmss). 
* Minimize the window and sbRenamer will hide itself in the system tray. If a file is renamed, you will see a short notification
To unhide, click the icon in the system tray or right-click and select **show**

That's all

