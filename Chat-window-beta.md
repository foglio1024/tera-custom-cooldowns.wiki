## Proxy
### **Disclaimer:** some Tera publishers are against the use of software like tera-proxy (and even Shinra or TCC), so if your publisher decides to ban everyone who uses proxy and other software, I won't be responsible for any account ban, new elin-locked classes or Argon invasions.

An MMORPG chat is one of the most important ways to interact with the game and other players, therefore also TCC chat requires a way to send inputs to the game, such as requesting a tooltip for a clicked item or details for a LFG advertisement. TCC achieves this by using tera-proxy, which allows TCC to send data to Tera servers. More info about tera-proxy can be found [here](https://meishuu.github.io/tera-proxy/). The module which allows proxy-TCC communication can be found [here](https://github.com/Foglio1024/tcc-stub). 

## S1UI_Chat2.gpk

Since v0.5.9, TCC and tcc-stub require a modified version of the S1UI_Chat2.gpk file, which can be found [here](https://github.com/neowutran/S1UI_chat2/blob/master/S1UI_Chat2.gpk) (thanks to Neowutran and Gl0 for finding a way to make it work).

**Note:** this version of the chat gpk doesen't show any message.

### How to install tcc-stub module
- Go to the module repository [here](https://github.com/Foglio1024/tcc-stub) and press **Clone or download** --> **Download ZIP**. 
- Open your tera-proxy folder and go to **/bin/node_modules**.
- Create a new folder **tcc-stub** and extract index.js there.

## Features overview
- No censored words
- Mentions highlight
- Point of interest text displays location name
- WTS/WTB/WTT messages redirected from Global to Trade 
- +12 and +15 dedicated channels
- Configurable message cap
- Message number count
- Timestamps
- Custom trade offers design
- Spam filter
- Custom LFG bar on top of the chat
- Custom player tooltip displayed when clicking a player's name (works also when clicking player names ingame in LFG/friendlist windows)
- Custom apply message design

## Details
### Mentions
![mentions](http://i.imgur.com/52oENce.png)

When one of your characters' name is written in chat, that message's header is highlighted. TCC will check if the message contains any of the names of the character on the current account.

### Custom player tooltip
![tooltip](http://i.imgur.com/ZTZzDxF.png)

A custom tooltip with interaction options will be displayed when clicking a player's name in chat. This tooltip will be also displayed when right-clicking entries in ingame LFG window or players in your friend list. The tooltip will display target's info and some buttons for interaction (party invite, guild invite, inspect, whisper, (un)block, (un)friend).

**Note**: the Block action will not show any confirmation window before adding someone to block list (like it was before last patch).

### Point of interest
![poi](http://i.imgur.com/8AzHxdJ.png)

Linked locations will display <Region - Area> instead of \<Point of interest.\>. Hovering a location will display its map as shown [here](https://www.youtube.com/watch?v=-E2PUrQXG8M).

All normal map markers (npc, dungeons) and zone names are not displayed for now. I'm not sure if I'll add those later on.

UPDATE: this could be changed later so that TCC will show ingame map instead of custom one.

### Trade messages redirection
![trade](http://i.imgur.com/PTLVKgZ.png)

Global messages containing WTB/WTS/WTT keywords will be moved to a custom channel labeled as "Global" but having Trade chat color.

### Enchant channel
![enchant](http://i.imgur.com/q4OM1qw.png)

System messages of +12 and +15 enchants will be moved to respective custom channels, displaying only the player name and the enchanted item.

### Spam filter
![spam](http://i.imgur.com/VmFUn1i.png)

Before adding new messages to the chat, TCC will check if a message with the same text from the same author is already present in the last few (configurable amount) messages and the message will be discarded if the check is positive.

### Custom LFG bar
![lfg](http://i.imgur.com/WoRhKLn.png)

![lfg_info](http://i.imgur.com/OlbG0MP.png)

Currently advertised LFG messages will be shown on a bar on top of the chat tabs. Labels display the first word of the lfg message if it's short enough, else "LFG" is displayed. Hovering an LFG will show a tooltip containing the owner name and the full lfg message. Clicking an LFG will show the in-game Group Info window (as stated in the Issues below, the message in this window will not be updated). LFGs which have not been advertised for more than 3 minutes will be automatically removed. Every time an LFG is publicized, its background will slightly flash.

### Custom apply message design

![apply](http://i.imgur.com/GrQbxiF.png)

Instead of showing in whisper, applies will have their own channel and message design, with Accept, Inspect and Decline buttons. All the three buttons require proxy to work.

### Custom trade offer design

![trade](http://i.imgur.com/gJpuwsd.png)

Broker offers will be displayed in a custom message design, with Accept and Decline buttons, starting and offered prices. The buyer's name will be displayed as message author and it will be possible to click on it to show common interaction functions (whisper, inspect, etc) like any other message.


### Misc
**Collapsed messages**

![collapsed](http://i.imgur.com/x6f5owy.png)
 
When a message extends on multiple rows, it will be collapsed when new messages are received. The tip of the message's header will be colored in gray and the full message will be shown by passing mouse over it.

## Chat window interaction
TCC chat does not provide a text input, so you'll have to use the ingame chatbox to write messages. The best way to keep things clean is to make an empty tab in ingame chat, and place TCC chat inside it, leaving the input text box under it.

The chat window behaves in a slightly different way compared to the other ones. It doesen't have a "Click through" option, but only a "Hide" option if you're not planning to use it. It doesen't have a "Scale" option (not sure if it will be added later). It will disappear when you tab out of Tera like the other windows. Unlike the other windows, it doesen't have autodim feature, but it will disappear if there are no new messages for 15 seconds. 
**Note:** when the chat window is hidden, it will NOT be clickthru, so make sure to move your mouse away from it before switching out of the game's UI mode, or it will block your mouse clicks preventing you from using skills.
When the chat is not visible, you can move mouse over it to make it reappear. The 15 seconds timer will restart once the mouse is moved out of it and it will not run as long as the mouse is still over of the window.

## Known issues
- LFG Group Info window title doesen't update when selecting different LFGs
- Some linked items don't show tooltips (may be fixed later, not sure) - **UPDATE:** fixed by using new Chat2.gpk
- Going back to character selection screen and reconnecting may crash tera-proxy - **UPDATE:** probably fixed
- Large messages may temporary leave empty space in chat, until new messages fill it - **UPDATE:** kinda fixed by using collapsed messages, but still buggy sometimes
- Some maps may display incorrect position of points of interest or cropped map images (mostly in open or instanced dungeons)
- Chat may not automatically scroll to bottom after switching tabs
- Chat colors and tabs can't be configured (colors may become configurable via in-game chat later on)
- Font size can't be configured
- Chat window size can't be configured
- Text doesn't wrap correctly in some cases (for example, items with long names are not split, but the whole item name is put on the second row) - **UPDATE:** fixed by splitting each item in separate words, this makes the background glow separatedly for each word when mouse-hovered, which is not really an issue but it may be fixed later
- Some system messages may be missing or not formatted correctly (report these with screenshots if possible)
- When inspecting via the "Inspect" button, the inspected person's window must be closed before inspecting someone else
- When whispering via "Whisper" button, chat must be open (like when pasting dps with ShinraMeter)
- Linked quests don't show any info (and never will - cba to parse the huge quest database only to get a "You already completed this quest." message 90% of the times) - **UPDATE:** fixed by using new Chat2.gpk
- (not really an issue) LFG bar shows only actually advertised lfgs (any lfg which is not being advertised will not be displayed)
- LFG bar can display duplicated lfgs
- (not really an issue and can't be done otherwise anyway) High CPU usage when scrolling the chat

## Limitations if tera-proxy is not available
- Player tooltips will not be displayed when clicking a player's name in chat
- Default in-game player tooltips will be displayed when clicking on a player's name in LFG/friendlist windows
- Clicking TCC's LFGs will not display its LFG details window
- Clicking on linked items in chat won't do anything
- Interaction with broker offer messages won't be possible
- Interaction with party apply messages won't be possible