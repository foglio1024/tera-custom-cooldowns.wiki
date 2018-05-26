## Cooldowns bar
TCC's cooldown bar is very similar to TERA one, but it's fully configurable, with some extra features.
#### Main differences with ingame UI
- Skill icons are round instead of square
- Can be set to two different modes `Normal` or `Fixed`
- Can show cooldown of some passive skills, like `Dragon Power`

## Boss window
It shows bosses and adds stats.
#### Main differences with ingame UI
- Can show multiple bosses (as big hp bar) and an unlimited amount of adds (small hp bars)
- Shows enrage status for both bosses and mobs, next enrage percentage, enrage duration, enrage history
- Shows the name of the current aggro holder

**Note:** only "standard" enrage pattern is supported at the moment (36 seconds enrage every 10% unenraged damage), but more patterns will be added in the future.
TCC's bar shows also current/max HP amount for current boss.

## Character window
This window is very similar to ingame one. It shows player's class icon, laurel, name, level, item level, HP/MP/RE bars and combat status. 
#### Main differences with ingame UI
- Shows both numeric and percentage HP at the same time.

## Buffs window
Similar to TERA buff bar but with different design and buff placement. It consists of 3 rows: infinite buffs, normal buffs, debuffs.
#### Main differences with ingame UI
- Cleaner placement of buffs in 3 rows

## Class window
This window doesen't have an ingame counterpart. It shows info related to the class you're currently logged in.

## Flight gauge
Shows flight energy with clean design.
#### Main differences with ingame UI
- Appears only when flight energy is below maximum

## LFG window - `proxy` `gpk`
Shows the list of current LFG listings.
#### Main differences with ingame UI
- Can be set to hide WTS/WTB/WTT messages
- Twitch links are displayed in purple and can be clicked
- Trade LFGs are showed using default trade chat color
- Shows applicants list (`Shift+Y` window ingame) merged into player's LFG with buttons to Accept/Inspect/Decline

## Group window - `proxy for some features`
Displays party/raid members and group-related options.
#### Main differences with ingame UI
- Displayed buffs can be configured
- Hovering a member's name will display basic gear info and current location
- Members are ordered in 3 different columns depending on their role
- Displays group size, alive/ready members counters

## Chat window - `proxy` `gpk`
Fully configurable chat rework, showing extra info with better design.
#### Main differences with ingame UI
- LFG messages are displayed in a separate row to avoid spam
- http links can be clicked
- Ignores ingame censor
- Highlights messages mentioning current player
- Enchant messages have their own channel
- Features a configurable spam filter
- Shows timestamps
- Messages amount cap is configurable
- LFG apply messages show Accept/Inspect/Decline buttons
- WTS/WTB/WTT messages written in global are "redirected" to trade channel
- Linked locations show the actual name of the location
- Twitch channel showing messages from your Twitch chat

## Player menu - `proxy`
Restyle of player right-click menu. It shows when clicking names of players in chat (ingame and TCC), LFG window (ingame and TCC), friend list.
#### Main differences with ingame UI
- Inspect button
- Whisper button
- Moongourd info button

## Info window
This window displays various info about your characters, like dungeon runs, credits, tokens, gear level and exp.

## Floating button
A small black bar hidden in the left border of the screen. Can be expanded by passing mouse over it, to show LFG button, Info window button, Settings button.

## Tray icon
TCC is not visible in application bar or in alt-tab windows. It is directly minimized to tray after the splash screen is closed. Right-click the tray icon to show the Close button or double click it to open settings.