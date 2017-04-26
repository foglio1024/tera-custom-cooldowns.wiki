## Requirements
* .NET Framework -> https://www.microsoft.com/net/download
* Winpcap -> https://www.winpcap.org/ (check ShinraMeter prerequisites if not using Winpcap [here](https://github.com/neowutran/ShinraMeter/wiki#prerequisite))

## Download
https://github.com/Foglio1024/Tera-custom-cooldowns/releases

## Changelog
- **v0.2.5 - 26/04/17**
   - Added autoupdater. It will check for updates and ask the user to download and update to new version.
   - Fixed ninja's Burning Heart cooldown.
   - Other fixes.
- **v0.2.4 - 25/04/17**
   - Fixed [Issue#20](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/20)
- **v0.2.3 - 25/04/17**
   - Added HH phase 1 specific boss gauges [window](http://imgur.com/9JCM1Tl). Boss' buffs are shown [below](http://imgur.com/dm1vNKY) and refer to the selected boss. Current boss is automatically selected when moving around the area: [example](https://youtu.be/ZUjI1nc9yx4) **(not fully tested)**.
   - Added [purple HP bar](http://imgur.com/kJc1gnB) when receiving debuffs.
   - TCC is now hidden during loading screens.
   - Number under yellow arrow in boss gauge changed to show enrage time remaining when boss is enraged.
   - Boss enrage indicator removed.
   - Various fixes.
- **v0.2.2 - 23/04/17**
   - Added tooltips for buffs. 
- **v0.2.1 - 23/04/17**
   - Various layout changes and fixes (including [Issue#19](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/19))
   - Changed stamina bar color for some classes
- **v0.2.0 - 21/04/17**
   - Images separated from main application. User will be asked to download them in case a new database version is released. (see [Issue#15](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/15))
   - Database now includes only icons actually referenced by current skills and abnormalities (can be found [here](https://github.com/Foglio1024/tera-used-icons)).
   - Fixed laurels. [Issue#16](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/16)
   - Fixed connected skills [Issue#17](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/17)
- **v0.1.6 - 19/04/17**
   - Fix for [Issue#14](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/14)

- **v0.1.5 - 19/04/17**
   - Removed "Force visibility" button. Visibility is now forced at each refresh with a new method (thanks to GI0 for this). It should now finally fix [Issue#11](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/11).
- **v0.1.4 - 18/04/17**
   - [Issue#11](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/11) Added tray icon menu button to force windows visibility (should be used to fix windows randomly disappearing or going behind TERA window)
   - [Issue#12](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/12) [Issue#10](https://github.com/Foglio1024/Tera-custom-cooldowns/issues/10) Reworked user list parser (should now avoid crash for non-english versions) 
   - Added error dumping to file. If TCC crashes, last error is saved in error.txt. Please attach it if you open an issue to report any crash.

- **v0.1.3 - 16/04/17**
   - Removed stamina circle (probably fixing crash when switching characters and improving performance)
   - Moved stamina to character window under HP/MP bars
   - Fixed elements being hidden as default
   - Added default positions for elements when settings file is not found or corrupted
   - Made database smaller for faster upload and application startup

- **v0.1.2 - 13/04/17**
   - Fixed app crashing when playing warrior
   - Fixed boss bar not being showed again when unhiding it
   - Fixed click-thru setting not being applied at startup

- **v0.1.1 - 13/04/17**
   - Fixed app crashing when setting click thru
   - Removed edge circle
   - Added Valkyrie data
   - Added Hide option for each element (right click on element > Hide); elements can be enabled again from tray icon
   - Fixed some elements positions not being saved; positions and hidden status are saved in settings.csv

- **v0.1.0 - 02/04/17**
   - Initial release 

## Basic usage
Just open the application before starting tera (just like DPS meter).
**Note:** UI will not be showed if Tera is in Fullscreen mode, so run Tera in ***Windowed*** or ***Windowed Fullscreen*** modes to be able to see it.

TCC runs minimized in system tray. Right click icon to enable click-through or to close the app.

## Known issues
* UI performance and lag issues.
* When a boss has too many buffs/debuffs, some of them are showed on a second row, but they are clipped.

## Planned features
* Player's buffs/debuffs bar [**added in v0.1.0**]
* Party/raid UI
* Class-based UI elements
* Settings window