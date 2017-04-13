## Requirements
* .NET Framework -> https://www.microsoft.com/net/download
* Winpcap -> https://www.winpcap.org/ (check ShinraMeter prerequisites if not using Winpcap [here](https://github.com/neowutran/ShinraMeter/wiki#prerequisite))

## Download
https://github.com/Foglio1024/Tera-custom-cooldowns/releases

## Changelog
- **v0.1.0 - 02/04/17**
   - Initial release 

- **v0.1.1 - 13/04/17**
   - Fixed app crashing when setting click thru
   - Removed edge circle
   - Added Valkyrie data
   - Added Hide option for each element (right click on element > Hide); elements can be enabled again from tray icon
   - Fixed some elements positions not being saved; positions and hidden status are saved in settings.csv

- **v0.1.2 - 13/04/17**
   - Fixed app crashing when playing warrior
   - Fixed boss bar not being showed again when unhiding it
   - Fixed click-thru setting not being applied at startup
## Basic usage
Just open the application before starting tera (just like DPS meter).
**Note:** UI will not be showed if Tera is in Fullscreen mode, so run Tera in ***Windowed*** or ***Windowed Fullscreen*** modes to be able to see it.

TCC runs minimized in system tray. Right click icon to enable click-through or to close the app.

## Known issues
* [Ninja] Attunement's cooldown is not displayed sometimes.
* [Boss]  Boss' HP bar location is not saved when TCC is closed.
* [Warrior] Warrior's edge circle may be glitchy (won't be fixed as it will be replaced by ingame circle soon)

## Planned features
* Player's buffs/debuffs bar [**added in v0.1.0**]
* Party/raid UI
* Class-based UI elements
* Settings window