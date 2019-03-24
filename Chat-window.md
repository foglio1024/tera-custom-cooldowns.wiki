## Proxy
### **Disclaimer:** some Tera publishers are against the use of software like tera-proxy (and even Shinra or TCC), so if your publisher decides to ban everyone who uses proxy and other software, I won't be responsible for any account ban, new elin-locked classes or Argon invasions.

An MMORPG chat is one of the most important ways to interact with the game and other players, therefore also TCC chat requires a way to send inputs to the game, such as requesting a tooltip for a clicked item or details for a LFG advertisement. TCC achieves this by using tera-proxy, which allows TCC to send data to Tera servers. More info about tera-proxy can be found [here](https://meishuu.github.io/tera-proxy/). **Download Caali's proxy version on [Tera Proxy discord](https://discord.gg/dUNDDtw)**. The module which allows proxy-TCC communication can be found [here](https://github.com/Foglio1024/tcc-stub). 

## S1UI_Chat2.gpk

Since v0.5.9, TCC and tcc-stub require a modified version of the S1UI_Chat2.gpk file, which can be found [here](https://github.com/Foglio1024/S1UI_chat2/blob/master/S1UI_Chat2.gpk) (thanks to Neowutran and Gl0 for finding a way to make it work).

**UPDATE:** a new version of S1UI_Chat2.gpk based on Patch 75 UI revamp can be found [here](https://github.com/Foglio1024/S1UI_chat2/blob/master/p75/S1UI_Chat2.gpk).

**Note:** this version of the chat gpk doesen't show any message.

### Warning: make sure you have proxy running before starting the game with this gpk, as it generates invalid chat messages that are sent to server if proxy is not there to block them.

### How to install S1UI_Chat2.gpk (old UI)
- Download `S1UI_Chat2.gpk` from [here](https://github.com/Foglio1024/S1UI_chat2/blob/master/S1UI_Chat2.gpk)
- Follow [Ingame UI removal](https://github.com/Foglio1024/Tera-custom-cooldowns/wiki/Ingame-UI-removal) instructions, but use the previously downloaded file instead of empty gpk

### How to install S1UI_Chat2.gpk (new UI)
- Download `S1UI_Chat2.gpk` from [here](https://github.com/Foglio1024/S1UI_chat2/blob/master/p75/S1UI_Chat2.gpk)
- Optional: Download `S1UI_Balloon.gpk` from [here](https://cdn.discordapp.com/attachments/436886282413539329/488372465928765453/S1UI_Balloon.gpk) to fix chat balloons text color
- Follow [Ingame UI removal](https://github.com/Foglio1024/Tera-custom-cooldowns/wiki/Ingame-UI-removal) instructions, but use the previously downloaded files instead of empty gpk
- Open your `TERA/Client/S1Game/Localization/<region>/GFxUI` file with notepad and do the following:
   1. find the lines starting with `NormalFont` and `NormalFont_B` 
   2. duplicate them and replace `NormalFont` with `BasicFont`

You should end up with the following:
```ini
[Fonts]
...
NormalFont=stuff
NormalFont_B=stuff2
BasicFont=stuff
BasicFont_B=stuff2
...
```

**Note:** `S1UI_Balloon.gpk` and GFxUI modification are not required for client version 75 or newer (awaken 2 patch).

### How to install tcc-stub module
- Go to the module repository [here](https://github.com/Foglio1024/tcc-stub) and press **Clone or download** --> **Download ZIP**. 
- Open your tera-proxy folder and go to **/bin/node_modules**.
- Create a new folder **tcc-stub** and extract everything there (or just module.json if you're using Caali's proxy)


## Features overview
- No censored words
- Mentions highlight
- Point of interest text displays location name
- WTS/WTB/WTT messages redirected from Global to Trade 
- +7, +8 and +9 dedicated channels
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

#### Mentions popup
![mentions_popup](https://i.imgur.com/BB1ft70.png)

Tabs will show a counter for mentions next their name. Hovering this number will show a popup containing all the mentions in that tab. If you press `Go to` on a mention message, it will scroll the chat to that message. Pressing the `X` button will remove that mention from all the tabs containing it. The `Clear all` button will remove all the mentions and the counter.



### Custom player tooltip
![tooltip](http://i.imgur.com/ZTZzDxF.png)

A custom tooltip with interaction options will be displayed when clicking a player's name in chat. This tooltip will be also displayed when right-clicking entries in ingame LFG window or players in your friend list. The tooltip will display target's info and some buttons for interaction (party invite, guild invite, inspect, whisper, (un)block, (un)friend).

**Note**: the Block action will not show any confirmation window before adding someone to block list (like it was before last patch).

#### Moongourd integration
Since v1.0, a new button was added to player tooltip. Hovering this button will show the 5 most recent moongourd parses for the selected player.

### Point of interest
![poi](http://i.imgur.com/8AzHxdJ.png)

Linked locations will display <Region - Area> instead of \<Point of interest.\>. 

### Trade messages redirection
![trade](http://i.imgur.com/PTLVKgZ.png)

Global messages containing WTB/WTS/WTT keywords will be moved to a custom channel labeled as "Global" but using Trade chat color.

### Enchant channel
![enchant](http://i.imgur.com/q4OM1qw.png)

System messages of +7, +8 and +9 enchants will be moved to respective custom channels, displaying only the player name and the enchanted item.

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

## Chat window interaction
TCC chat does not provide a text input, so you'll have to use the ingame chatbox to write messages. The best way to keep things clean is to make an empty tab in ingame chat, and place TCC chat inside it, leaving the input text box under it.

The chat window behaves in a slightly different way compared to the other ones. It doesen't have a "Click through" option, but only a "Hide" option if you're not planning to use it. It doesen't have a "Scale" option (not sure if it will be added later). It will disappear when you tab out of Tera like the other windows. Unlike the other windows, it doesen't have autodim feature, but it will disappear if there are no new messages for 15 seconds. 
**Note:** when the chat window is hidden, it will NOT be clickthru, so make sure to move your mouse away from it before switching out of the game's UI mode, or it will block your mouse clicks preventing you from using skills.
When the chat is not visible, you can move mouse over it to make it reappear. The 15 seconds timer will restart once the mouse is moved out of it and it will not run as long as the mouse is still over of the window.

## Tabs customization guide

The popup opened by the cogwheel icon in chat window will now display the "Tabs" tab:

![c][1]

It will display all the current chat tabs. Click on "Add chat tab" to create a new tab:

![c][2]

Click on its name (next to the red X) to edit it:

![c][3]

If no channels/authors are added, the tab will display every message without any filter:

![c][4]

To add filters, you can open the dropdown menu next to the "Channels" label to select the channels you want to be displayed in that tab:

![c][5]

Once you selected it, press + to add it:

![c][6]

It will appear under the "Channels" section:

![c][7]

As you can see, the tab will now display only the message from the selected channel:

![c][8]

Note that the filtering is done live, so unlike ingame chat, new tabs will display existing messages if they match the filters (eg. a newly created guild tab will immediatly display guild messages received before the tab was created).

You can also add author filters. An author filter only displays message from that user (system messages should be filtered using the "System" author filter. To add this filter, type the name in the text box and press + to add it:

![c][9]

As you can see, the name has been added to the "Authors" section and the chat now only displays messages from that user, in the specified channel:

![c][10]

### Deleting tabs and filters

Press the red X next to the tab name to delete the tab. Or press on the black X in the colored ellipse to delete a single filter.

**Note:** if TCC doesen't allow you to type in the text boxes, press on the chat window and select the text box again.

**Note 2:** channels disabled via the "Globally enabled channels" tab will not be displayed after being re-enabled, as this way of disabling channels makes TCC discard unwanted messages.

### Twitch chat support

Starting with v0.8.25 it's possible to see messages from Twitch chat in TCC chat.

![twitch][11]

To configure it go to Settings > Misc settings and fill the three twitch settings fields.
- **Twitch username**: your twitch username (example: twitch.tv/**username**)
- **Twitch token**: secret token generated by visiting https://twitchapps.com/tmi/ (include the `oauth:` part too) -- **Warning: TCC text field won't hide this token, so be careful to not show it to anyone when pasting or opening settings.**
- **Twitch channel name**: chat channel name you want to receive messages from. You usually want to see messages from your main chat, which usually matches the username.

![twitch settings][12]

After all fields are filled, press Connect and you should start seeing messages coming from your channel's twitch chat.

[1]: http://i.imgur.com/QDw7MYS.png
[2]: http://i.imgur.com/pjvpyCt.png
[3]: http://i.imgur.com/kyS1SYy.png
[4]: http://i.imgur.com/mqv68Sz.png
[5]: http://i.imgur.com/DEVqHM0.png
[6]: http://i.imgur.com/E6baK19.png
[7]: http://i.imgur.com/Rzq7nMz.png
[8]: http://i.imgur.com/bv1S40t.png
[9]: http://i.imgur.com/yUWPbrd.png
[10]: http://i.imgur.com/60ktwD9.png
[11]: https://i.imgur.com/M9uEUdQ.png
[12]: https://i.imgur.com/wSI5HAt.png
## Known issues
- LFG Group Info window title doesen't update when selecting different LFGs
- Chat may not automatically scroll to bottom after switching tabs
- Chat colors can't be configured
- Font size can't be configured
- Some system messages may be missing or not formatted correctly (report these with screenshots if possible)
- When inspecting via the "Inspect" button, the inspected person's window must be closed before inspecting someone else
- When whispering via "Whisper" button, chat must be open (like when pasting dps with ShinraMeter)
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