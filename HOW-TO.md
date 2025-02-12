### This will be a collection of How to which is mostly posted on the [`DISCORD SERVER`](https://discord.gg/9JEgZsfhex )
### In addition to [TIPS](./TIPS), this will be more for "targeted customizations" 

## Waybar Costumization
huge thanks to @dwilliams62 for posting this to Discord

1.) The waybar config files are located in `~/.config/waybar`  

There are several directories and two files `config`  and `style.css`  that are linked to the config files themselves   Do not edit theses files.  
 
The files that start with `Modules...`    Are the available widgets you can use on the waybar.    I.e. clock, workspace numbers, etc ...

Using your favorite filemanager, go to the `configs` directory.    Make a duplicate of the config file you want to modify.   I am going to modify the default laptop v3.

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/1.Waybar-dirs.png" />

2.) Here I have copied two different ones.  I renamed them to start with a number so when I switch the waybar theme they will be at the top of the list

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/2.Waybar.png" />

3.) Using an editor I edit the config file.   This config file has three major sections  `modules-left`,  `modules-center`, and `modules-right`     Starting with the left I removed some widgets I didn't want like weather, light_dark switcher.  I deleted the line.

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/3.Left-Modules-b4.png" />

4.) So now it looks like this:

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/4.Left-Modules-after.png" />

5.) I do something similar on the center one.  It had kanji characters for the days of the week.  I removed the word "kanji" from that workspaces line.  Leaving the `#` so I will get numbers instead.

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/5.Center-Modules-b4.png" />

6. After

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/6.Center-Modules-after.png" />

7. For the right side I removed some, but also change the audio controls from a "group" which will open when you hover over it, to just the controls   When I hover over that I can immediately use the scroll wheel to change volume.   I also added two launchers, one for terminal, one for file manager.   Just to show you that you can add widgets that are defined in the Modules files   
Before:

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/7.Right-Modules-b4.png" />

8. After, I removed the network monitor and keyboard widgets as well.

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/8.Right-Modules-After.png" />

9. I then went to the `Styles`  directory and made a copy of the style I wanted for my waybar.    The system I am using has a 4K display.  So the waybar is very small.   I edited the CSS file to increase the font size.  By increasing the font percentage.

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/9.Font-size-b4.png" />

10. I changed it from 97% to 104%     Save the file and exit and then 

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/10.Font-size-after.png" />

11. Change the waybar theme to you modified file  SUPER + ALT + B

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/11.Waybar.png" />

12. Change the style to you modified version   SUPER + CTRL + B

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/12.Waybar.png" />

13. Waybar before

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/13.Waybar-before.png" />

14. Waybar after

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Tutorials/Waybar/14.Waybar-after.png" />


## QT APPS theming
- This is for those who have installed hyprland alongside kde/plasma

- by default QT apps theming are done by kvantum-manager through qt5ct / qt6ct 

- if you want to use the themes you have set on your plasma, you need to edit the ENV-Variables

- edit `~/.config/hypr/UserConfigs/ENVariables.conf`

- edit these two lines
```
env = QT_QPA_PLATFORMTHEME,qt5ct
env = QT_QPA_PLATFORMTHEME,qt6ct
```

- look like this
```
env = QT_QPA_PLATFORMTHEME,kde
#env = QT_QPA_PLATFORMTHEME,qt6ct

you may also try to edit this

env = XDG_CURRENT_DESKTOP,Hyprland
env = XDG_SESSION_DESKTOP,Hyprland

to look like this

env = XDG_CURRENT_DESKTOP,kde
env = XDG_SESSION_DESKTOP,kde
```
```
possibly add:
env = QT_STYLE_OVERRIDE,Breeze 
note:
Breeze is your theme
```


Please take note that these are information I have gathered from reddit.

I have not tried since I only have hyprland on my system


- Option 2, Use / launch kvantum-manager

  


