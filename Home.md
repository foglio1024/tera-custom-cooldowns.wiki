TCC is a custom-style replacement for some of the TERA Online UI elements with improvements and extra features. 

### Important note
As opposed to what many people think, TCC was not meant to increase TERA fps. Some people report to have had fps gains by removing ingame UI and using TCC only. This may be true on some setups, but in general having an additional graphical application running on top of your game is likely to negatively affect game performance in low-mid tier computers. 
As TCC is a graphical application rendering many items with animations in real time, it will require a certain amount of CPU/GPU resources. If this is too much for your system you'll notice fps drops, stuttering, slowing down of other software or proxy modules. If this is the case consider tweaking TCC settings to:
- remove TCC elements you may not need
- disable some other features like party members MP, buffs, chat messages animations, etc.
- disable high priority
- disable software rendering if you're on dual GPU system
- run TCC on integrated GPU and game on dedicated GPU


## Requirements
Same requirements as [ShinraMeter](https://github.com/neowutran/ShinraMeter/wiki#prerequisite).

## Download & changelogs
https://github.com/Foglio1024/Tera-custom-cooldowns/releases

[![Donate](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/foglio1024)

## Installation
### TERA Toolbox [[Video guide]](https://youtu.be/oj4lTq8eMZM)
The recommended way to install TCC is to use TERA Toolbox (you can find it in the **[TERA Toolbox discord](https://discord.gg/dUNDDtw)**).

1. Open TERA Toolbox
2. Switch to `Get More Mods` tab
![](https://cdn.discordapp.com/attachments/508588652243451937/626694654301175818/unknown.png)
3. Search for TCC using the filter text box
![](https://cdn.discordapp.com/attachments/508588652243451937/626695032619139072/unknown.png)
4. Stop TERA Toolbox first, then press the "TCC (TERA Custom Cooldowns)" install button
![](https://cdn.discordapp.com/attachments/508588652243451937/626697940571914240/unknown.png)
5. Start TERA Toolbox again
![](https://cdn.discordapp.com/attachments/508588652243451937/626698636356616203/unknown.png)
6. TERA Toolbox will now install TCC and its dependencies automatically. You can follow installation progress in the `Log` view
![](https://cdn.discordapp.com/attachments/508588652243451937/626699220296007701/unknown.png)
---
### Standalone (not recommended)
![](https://media.discordapp.net/attachments/508588652243451937/626702203138211840/unknown.png?width=400&height=200)

Standalone Installation guide: https://foglio1024.github.io/Tera-custom-cooldowns/

## FAQs
- ### **How can I stream TERA including TCC?**
  - Use Screen Capture mode.
- ### **I want to revert my chat, but after restoring the file my ingame chat is still broken.**
  - Try to resize it or just reset UI settings. 
- ### **How do I remove ingame UI?**
   - Check the dedicated [wiki page](https://github.com/Foglio1024/Tera-custom-cooldowns/wiki/Ingame-UI-removal "wiki page").
- ### **TCC is still not working. What do?**
   - Make sure that you meet the [requirements](https://github.com/Foglio1024/Tera-custom-cooldowns/wiki#install-instructions-for-dummies "requirements") and that you followed the [instructions](https://foglio1024.github.io/Tera-custom-cooldowns/ "instructions") correctly.
- ### **I press X button but it does nothing.**
   - Most of interactive features in TCC require proxy (and some of these require modded S1UI_Chat2.gpk too). Here's a list of these features:
      - Leave party
      - Loot settings
      - Disband party
      - Delegate leader
      - Kick player
      - Add to friends
      - Remove friend 
      - Invite to party
      - Invite to guild
      - Inspect
      - Open LFG window
      - Accept LFG apply
      - Refuse LFG apply
      - Post/Edit LFG message
      - Publicize LFG message 
      - Remove LFG message
      - Apply to LFG
      - Reset instance
      - Block/Unblock user 
      - Show player menu 
      - anything else related to chat.

   So make sure that your proxy is running, that tcc-stub is installed correctly and that TCC is connected to it.
## Basic usage
Just open the application before starting tera (just like DPS meter).
**Note:** UI will not be showed if Tera is in Fullscreen mode, so run Tera in ***Windowed*** or ***Windowed Fullscreen*** modes to be able to see it.

TCC runs minimized in system tray. Right click icon to close the app; double click to show settings window.

## Manual icon database download
Sometimes TCC is unable to check for database updates for some users. If this happens you can download it manually from [this repository](https://github.com/Foglio1024/tera-used-icons) by clicking `Clone or download` > `Download ZIP` and extracting everything in `TCC/resources/images/`.



## 한국어
[이 사이트의 번역본을 보시려면 여기를 클릭하세요](https://docs.google.com/document/d/1gigVVu7MqTQWiyRTPMnziLRNJX3jRpPyqEOaNLjbc58/edit?usp=sharing)