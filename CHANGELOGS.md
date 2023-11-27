## CHANGES

### v2.1.11 (still on branch)
- Dunst pywal
- some waybar styles renaming and some bug fixing / alignment

### v2.1.10
- mostly clean up / rewriting of scripts / and configs
- added new-wallaper (Anime-girl by Abyss)
- Random wallpaper auto change now increased timing to change every 15 mins

### v.2.1.9
- Changelogs now every released only and not on dates where made changes
- Added Fira Code Medium for Dunst
- Corrected Dark Light script (small mistake)
- changes of border and shadow colors based on pywal. As a result, the catppuccin themes have been dropped.
- Rofi-Power menu has been introduced. Thanks to @darkeddie
- Wlogout configs removed
- Clean up of scripts
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/v2.1.9/rofipower.png" /> 

### 23-Nov-2023
- Dark rofi theme enhanced 
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi5.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi-light1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi-light2.png" />

- more rofi screenshots [`Link`](https://github.com/JaKooLit/screenshots/tree/main/Changelogs-Screenshots/rofi-23-11-23) 

- Notes if manual upgrading.. To enable the semi transparent on the rofi themes, you need to copy the wal folder into your ~/.config . After that, choose wallpaper.. and once you relaunch rofi, you will get the semi-transparent.

- network speed waybar indicator module created called network#speed. NOTE!!!! that this is only available in Default layout! If you require on other layout, just add network#speed on which layout you wanted to appear
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/network-speed.png" /> 



### 22-Nov-2023
- Removal of unnecessary margins on waybar styles which causes misalignments of waybar modules in vertical layout
- fixed alignment of backlight module in vertical waybar layout

### 21-Nov-2023
- added a small file in ~/.config/hypr/ to indicate the version number. (Note that this will always be higher than the released version)

### 20-Nov-2023
- added Rose-Pine waybar style
- Officially moved Changelogs into WIKI
- waybar styles are tweaked

### 19-Nov-2023
- Created a wiki page to utilize a centralized tips and FAQ. And also to not over populate Readme page
- Tweaks on rofi themes
- Move distro installation of dots to releases instead of upstream
- samples of rofi-themes
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi2.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi4.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi6.png" />

- more rofi screenshots [`Link`](https://github.com/JaKooLit/screenshots/tree/main/Changelogs-Screenshots/rofi-19-11-23)  

### 16-Nov-2023
- added function to download from releases only and not from upstream repo
```bash
chmod +x release.sh
./release.sh
```

- changes on keybinds. Sorry but as usual, you can always change to your liking. - keybinds are also updated in the KeyBinds help (SUPER H)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/16-11-2023-KeyBinds.png" /> 

### 15-Nov-2023
- edited pywal.css waybar style.
- waybar configs and styles renamed.
- removed / added wallpaper
- dropped support for waybar layouts (gnome,plasma,all-sides)
- added new waybar flavours and design - huge credit to @Krautt
- some waybar layouts/styles does not really play well on vertical layout. Will find a fix in the future
- some new waybar screenshots. These are only few. You can MIX and MATCH however you prefer
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar2.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar3.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar4.png" />

- for more waybar screenshots, check [`Link`](https://github.com/JaKooLit/screenshots/tree/main/Hyprland-V2-Screenshots/waybar)


### 13-Nov-2023
- created a separated conf for Laptop (Laptops.conf) in ~/.config/hyp/configs . This was mostly from Keybinds.conf. This is just to easily identity for laptop Keybinds specific.

### 12-Nov-2023
- added monitor resolution for better rofi appearance
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/12-11-2023-resolution.png" /> 

### 11-Nov-2023
- Cleanup / renaming of waybar styles and layouts for human readable output
- added Catppuccin Mocha and Latte waybar themes
- Scripts and rofi adjustments in line with waybar cleaning and renaming
- Dark Light function wont change waybar style anymore. However, if Catpuccin waybar themes is in use, color will change according :)
- Drop support for "mauve" waybar style.. I think nobody is using it anyway :)
- Added random wallpaper switcher every 5 minutes. can adjust the timer by editing ~/.config/hypr/scripts/RandomWallpaper.sh. Wallpapers path can be adjust in ~/.config/hypr/configs/Execs.conf


### 10-Nov-2023
- Waybar styles menu. (SUPER SHIFT W) Thanks to @Krautt
- added different styles of hyprland/workspaces
- Some changes on waybar modules 
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/10-11-2023.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/10-11-2023-waybar-buttons.png" /> 

- added additional informations on HINTS! (SUPER H)
- added ricing tips (checkout Readme)
- renamed waybar styles

### 08-Nov-2023
 - some small tweak... I have made some small note on Wlogout.sh located in ~/.config/hypr/scripts . This is to adjust for screen resolution.

### 06-Nov-2023
- Hyprland-Dots-v2 Featuring rofi, kitty and pywal and adding Hint Button to Assist new users
- Screenshots
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/General/pywal-kitty.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/General/Rofi-Dark.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/General/Different-Waybar-Layouts.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-V2-Screenshots/General/Hint.png" />

- More Screenshots can be viewed here
-Hyprland-Dots-v2 Changes [`Link`](https://github.com/JaKooLit/screenshots/tree/main/Hyprland-V2-Screenshots/General)

### 04-Nov-2023
- Various clean up scripts (change all to !#/bin/bash shebangs) except pythons!
- Tweaked abit Wofi Beats (SUPER CTRL S) to have a better notification
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/04-11-2023-WofiBeats.png" /> 

- Returning wlogout and removing the previous logout menu (WofiPower.sh). Can be launch by pressing power button on waybar or (keybinds) CTRL ALT P
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/04-11-2023-wlogout.png" />
    

### 28-Oct-2023
- Various fixes / cleanup on waybar and modules
- added simple layout 2 (can be summoned with SUPER ALT W)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/28-10-23-Simple2Layout.png" /> 


### 26-Oct-2023
- Automatic nvidia gpu detection and setting WLR_NO_CURSORS of ENVariables.conf automatically

### 24-Oct-2023
- fix lots of waybar stylings
- introducing waybar separators (only in default)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/24-10-2-23-waybar-separator.png" /> 

#### 22 Oct 2023
- initial commit
- adding some waybar layouts (Super Alt W). YOu can also choose colors of your waybar panels (Super Shift W)
### 📷 Screenshots of changes. Click to magnify

<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/Waybar-Layout-Menu.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/waybar-all%20sides.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Changelogs-Screenshots/waybar-left-panel.png" /> 

