### Configuration
**After changing one of these options, make sure you select SAVE and restart listener**

+ Flightplan directory: select directory (browse) that you use for the flight plans, that is, where Simbrief-downloader stores the xml file
+ Filename format: choose ICAOICAO.xml if you use flight plans from Navigraph or ICAOICAO01.xml if you use Simbrief flight plans. Since version zibo rc5.3 use B738x as format to load the data from the xml. 
+ Auto start: Select if you want sbRenamer to start automatically
+ Auto hide: Select if you want sbRenamer to hide in the system tray
+ Save original XML: (default True): sbRenamer will copy the xml file to the format to be very safe, uncheck to rename.
+ Fileplan Rename: If set to "b738x" new fms plans will be renamed to b738x.fms. With "BOTH" the original fms file is copied. 
+ Log to file: select if you want a logfile. Probably needed if you find an issue
+ Log level: if logging to file is active, you can set the level

**After changing one of these options, make sure you select SAVE and restart listener **

### Manual configuration 
If needed you can edit the config.ini in the directory where you installed sbRenamer

### Running
* Now "Start" the sbRenamer
As soon as a file with an xml or fms extention is created in "Flightplan directory" this file is copied or renamed to the name specified. For now existing files will saved with timestamp in filename. For the ICAO naming the simbrief export format (ICAOICAO_YYYYMMDDHHmmss) is assumed. 
* Minimize the window and sbRenamer will hide itself in the system tray. If a file is renamed, you will see a short notification
To unhide, click the icon in the system tray or right-click and select **show**

That's all

