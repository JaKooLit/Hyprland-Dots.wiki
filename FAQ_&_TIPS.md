# TIPS and FAQ Section

## TIPS & TRICKS
#### 👋 Welcome to my Hyprland help, and tips and tricks #
#### See below for [FAQ](https://github.com/JaKooLit/Hyprland-Dots/wiki/FAQ_&_TIPS#-some-faq-on-jas-hyprland-dots)


> [!NOTE]
> All links will be based from v2.2.3 (ls ~/.config/hypr to check which Hyprland-Dots you currently have)
> If you have less than v2.2.3, please upgrade to v2.2.3 atleast

> [!TIP]
> Before changing any files or configuration, it is advisable to create a back-up. So you can easily revert back to original settings if things goes sideways.
- i.e. `cp fileName.conf fileName.bak`


#### ⌨️ Common Operation Keys
  >> Super = Windows Key

- common operations
  - > Super Shift   H        *keyhint* (Keyhints)
  - > Super         Return   *term* (`kitty`)
  - > Super         Q        *quit* (closes (not kills) the active window)
  - > Super Shift   Q        *quit* (closes a specified window)
  - > Super         D        *show app menu* (`rofi`)
  - > Super         F        *full screen*
  
- applications shortcuts
  - > Super         T		  *file manager* (`thunar`) - if you chose to install
    
- container layout
  - > uper   Shift   F           *toggle tiling/floating mode*
  - > Super  Alt     F           *toggle all windows in float mode*
  - > Super  left mouse button   *move window*
  - > Super  right mouse button  *resize window* (note! only in float mode)

- workspaces
  - > Super 1 .. 0         *switch to workspace 1 .. 10*
  - > Super Shift 1 .. 0   *move (follow) container to workspace 1 .. 10*
  - > Super CTRL  1 .. 0   *move (silent) container to workspace 1 .. 10*
  - > Super Tab            *cycle through workspaces*
  - > Super Shift Tab      *cycle previous workspaces*

- waybar
  - > Super Ctrl     B     *waybar style* (waybar)
  - > Super Alt      B     *waybar layout* (waybar)

- refresh waybar, swaync, rofi
  - > Super Alt      R     *reloads waybar, rofi, swaync*
- These are only some. All keybinds are located in  *~/.config/hypr/configs/Keybinds.conf*


#### 🖼️ wallpaper / styling stuff
  - > CTRL    ALT     w       *wallpaper shuffle* (right click on wallpaper   waybar module)
  - > Super           w       *wallpaper select* (click on wallpaper waybar    module) add more wallpaper in ~/Pictures/wallpapers  
  - right click on update   waybar module  *wallpaper cycle using swww* 
  - for the wallpaper styles and configurations, you can watch my video about it *https://youtu.be/6ZGzOjMJBe4*
  - scripts for wallpaper stuff are located in *~/.config/hypr/UserScripts* file names  `WallpaperAutoChange.sh` `WallpaperSelect.sh` `WallpaperRandom.sh` (first one for automatic wallpaper changed every 5 mins)
  - if your wallpapers are on a different path, edit the scripts above.


#### 💻 Monitor, executables, keybindings, window rules, 
  - files are located in *~/.config/hypr/UserConfigs* . View with SUPER E
  - Keybindings file is located here *~/.config/hypr/UserConfigs/UserKeybinds.conf*


#### 🖼️ Taking Screen shots (you may need to hold down the function (`fn`) key. You can change keybinds in *~/.config/hypr/UserConfigs/UserKeybinds.conf*)
  - Super PrintScr(button)       *full screenshot*
  - Super Shift PrintSrc(button) *active window screenshot*         
  - Super CTRL SHIFT PrintScr    *full screenshot + timer (5s)*
  - Super Alt PrintScr           *full screenshot + timer (10s)*
  - Super Shift S                *screenshot with swappy*


#### 🎗️ clipboard manager (cliphist)
  - Super Alt V   *launch the rofi menu of clipboard manager* 
    - > click to select the clipboard. And paste as normal (CTRL V or right click menu)
    - > to clean up clipboard manager, launch kitty (super enter) then type ```cliphist wipe```


#### ♨️ Adjusting fonts sizes and font scaling including waybar fonts
- nwg-look is a very good app. Use it to adjust your own preference. 
- for qt-apps, use qt5ct and/or qt6ct
- HiDPI users, I suggest you do the following to have a better appearance.
- > adjust scaling according to your taste by editing ~/.config/hypr/UserConfigs/Monitors.conf
- > adjust font size using nwg-look (GTK Settings)
- > You can tweak the fonts scaling in Font tab in nwg-look
- > Lastly, if desired, adjust waybar fonts sizes in ~/.config/waybar/styles/ . NOT the styles.css since that is only a symlink to the styles in waybar styles folder 


#### 💫 GTK and QT apps theming.
  - for GTK apps theming, use nwg-look (GTK Settings) utility. Its a very powerful gtk utility theming. Take note that when changing from Dark Light using the waybar button dark-light, the DarkLight.sh (~/.config/hypr/scripts) will take over. The Darklight.sh is looking for "Light" and "Dark" keywords in ~/.themes, ~/.icons, waybar [Light] or [Dark], ~/Pictures/wallpapers/Dynamic-Wallpapers 
  - For QT Apps theming, use qt5ct, and/or qt6ct and Kvantum Manager. By default, the qt-theme (set using kvantum), is set to Tokyo-Night theme. You can change the qt apps theme using kvantum-manager.


#### ⌨️ Keyboard passthrough for VM
  - kb_passthrough is disabled by default. To re-enable, edit `~/.config/hypr/UserConfigs/UserKeybinds.conf` At the bottom you will see the Keyboard passthrough


#### 🎗️ waybar customizations
  > [!TIP]
  > Rename your waybar configs and styles that you have costumized so it wont be overwritten during upgrade (plan for v2.2.4)

  - waybar font too big or too small. Edit the font-size in waybar styles located in ~/.config/waybar/styles/ . By default, it is set to 97%. After adjusting the GTK font scaling to your liking, edit all the waybar styles. Reduce or increase according to your needs. NOTE that its on percent %. You can also change to px whichever suits you. Note: This corresponds well with nwg-look (GTK Settings). So suggest to adjust first your font settings using nwg-look. And then adjust the waybar.

  - if you want 12h format instead of 24H format, edit the ~/.config/waybar/modules look for clock. for 12h format, should be like %I:%M%P; for 24H format, %H:%M:%S.. ensure to disable one format by adding // before that line. For clock formatting, you can use website: https://help.gnome.org/users/gthumb/stable/gthumb-date-formats.html.en

  - CPU Temperature:
    - to change from deg C to deg F , edit the ~/.config/waybar/modules look for "temperature". Change the format to "format": "{temperatureF}°F {icon}",
    - to fix the temperature if not showing correctly, edit the hwmon-path accordingly.
    - use this function to easily identify the hwmon path
      ```bash
      for i in /sys/class/hwmon/hwmon*/temp*_input; do echo "$(<$(dirname $i)/name): $(cat ${i%_*}_label 2>/dev/null || echo $(basename ${i%_*})) $(readlink -f $i)"; done 
      ```
    - look for `K10temp` for AMD CPU and `coretemp` for Intel CPU's
  
  - Weather.sh (Default weather app in waybar) edit ``~/.config/hypr/UserScripts/Weather.sh` to add your city. Make sure a major city in your Area. Delete rbn folder in ~/.cache and refresh waybar by either pressing SUPER SHIFT W or choose waybar layout SUPER ALT W. If wanted to use Weather.py for weather, edit weather module located in  ~/.config/waybar/modules
  - Starting from v2.2.10, the python based Weather script (`~/.config/hypr/UserScripts/Weather.py`) needs some tinkering on changing desired city. Explanation on the script

  - NOTE!!! some waybars layouts have a separate modules baked into their respective configs (ie Peony, Chrysanthemum, Camelia, etc) and does not get all modules from main waybar modules file. Edit each configs accordingly to your liking (~/.config/waybar/configs)

  - plenty waybar hyprland/workspaces to choose from. Circle, Roman Number, pacman, and workspace number and icons. Just assign accordingly on waybar configs. Check `~/.config/waybar/modules` for their modules names

  - Regarding the waybar keyboard module, If you want to add in different waybar layout, the module name is custom/keyboard. Kindly NOTE that this will read your kb_layout in your Settings.conf. to change kb_layout, add in your Settings.conf .... i.e. kb_layout=us,es,ru and then refresh waybar (SUPER ALT R), then you can change keyboard by left clicking the keyboard module.

  - unwanted waybar module:
    - Simplest is to edit `~/.config/waybar/modules` . Put // before or delete that module.
    - Or you dont really need to worry about since the modules not defined on waybar configs are not loaded.
    - So best and recommended to is to edit both the configs and styles that you prefer on configs and styles folder in  `~/.config/waybar` . Then simply load it. 


#### 🎗️ Hyprland configurations
  - *Hyprland* configuration files are in `~/.config/hypr/UserConfigs` with some settings `~/.config/hypr/configs` in  Can view using SUPER E (by default, will be opened with nano. You can edit default editor by editing `~/.config/hypr/scripts/QuickEdit.sh`
  - In Generaral, costumize your own dots in `~/.config/hypr/UserConfigs`
  - files located in this folder can be edited using editor of your choice.


#### 🧲 notes for nvidia gpu users
  - Do note that you need to enable or disable some items in ENVariables.conf file located in `~/.config/hypr/UserConfigs/ENVariables.conf`
  - a guide on wiki - https://wiki.hyprland.org/Nvidia/


#### 🔔 SwayNC
  - if you only want to use notification part of swayNC, edit ~/.config/swaync/config.json
  - look at the widgets part. you can disable by putting /* <widget> */ i.e. /*"buttons-grid",*/ or delete that line. Then you can refresh with `SUPER ALT R`

#### 🎗️ other notes
  - *Multimedia keys* - may not work for every keyboard may need to hold down the function (`fn`) key
  - Follow the wiki - https://wiki.hyprland.org/
  - Follow the github - https://github.com/hyprwm/Hyprland

#### 🎗️ ROFI BEATS & ROFI EMOTICONS
  - ROFI BEATS or ONLINE Music ( SUPER SHIFT M) (note: you may need to install yt-dlp or youtube-dl). You can edit the links of your choice. Script is located in `~/.config/hypr/UserScripts/RofiBeats.sh` .
  - EMOTICONS (SUPER ALT E) - useful for chats or messages ). Click to copy and CTRL V to paste

#### 💡 Reducing cpu usages / Battery saving
  - Hyprland has a nice animation but it cost cpu and gpu usages including ram usages.
  - On this dots, you can disable the borderangle animation in Hyprland settings under animations.
  - You can also disable blur, reduce the shadow etc
  - You can also refer to [`Hyprland Wiki`](https://wiki.hyprland.org/hyprland-wiki/pages/FAQ/#how-do-i-make-hyprland-draw-as-little-power-as-possible-on-my-laptop)


#### 📦 Flatpak GTK Themes Dark & Light
  - Using the Dark Light Theme switcher `` in the waybar (beside the calendar in Waybar Default Layout), you can switch your Flatpak apps to set the Dark / Light GTK themes. However, some system flatpak apps may not honor this
  - work arounds: execute these two commands: in your tty (kitty)
  - `sudo flatpak override --filesystem=$HOME/.themes`
  - `sudo flatpak override --filesystem=$HOME/.themes`

#### 🫥 Improving performance for Older Nvidia Cards using driver 470
  - [`SEE HERE`](https://github.com/JaKooLit/Hyprland-Dots/discussions/123#discussion-6035205)


#### 🔒 hypridle and hyprlock
  - hypridle and hyprlock still a fairly new packages designed for Hyprland. 
  - All configs are in  `~/.config/hypr/`. hypridle.conf and hyprlock.conf . Edit as you see fit for you       


<p>
<p>
## ❓ Some FAQ on Ja's Hyprland-Dots
</p>

> [!NOTE]
> All links will be based from v2.2.3 (ls ~/.config/hypr to check which Hyprland-Dots you currently have)
> If you have less than v2.2.3, please upgrade to v2.2.3 atleast

#### 🖥️ Will it work on a VM, VMware, Virtualbox or any virtualization?
- Most probably. Just ensure 3D acceleration is enabled. However, do take note that Hyprland performance on a VM is crap

#### 🖥️ It goes back to log-in Manager after install
- Check logs. Probably Hyprland or any other packages was not installed properly. Or if you are using a VM, See above
- You can also try to ran Hyprland manually. CTRL ALT F2 or F3, login as user. Once logged in, type Hyprland. If command not found, check installation log or you can re-ran script

#### ♨️ How to change wallpaper
- Just add your wallpaper in ~/Pictures/wallpapers and choose it with SUPER W.
- NOTE: wallpaper file name should not contain any space. you could use - or _ as spacers 
- However, do note that automatic wallpaper change still in effect by default. See below for disabling the automatic wallpaper change
- Dark & Light wallpapers are placed in `~/Pictures/wallpapers/Dynamic-Wallpapers/`
- If you want to change and make it permanent, edit `~.config/hypr/UserConfigs/Startup_Apps.conf`
 
#### ♨️ Rofi themes error on start
- Some users reported that they are getting rofi-theme error after upgrade like [THIS](https://github.com/JaKooLit/screenshots/blob/main/Errors/rofi-theme-error.jpg). Inorder to fix that open tty ( SUPER Enter) and execute this command 
```bash
ln -sf "$HOME/.cache/wal/colors-rofi-dark.rasi" "$HOME/.config/rofi/pywal-color/pywal-theme.rasi"
```

#### ♨️ Themes are broken when changing dark light or NO THEMES after installing even opted to install GTK Themes
- Ensure you have Tokyo Night Dark and Light themes installed. Check contents of ~.themes and ~.icons . If no contents, you can download from here [`GTK Themes & Icons Link`](https://github.com/JaKooLit/GTK-themes-icons)
- Press the dark light button on waybar "" to switch between dark or light and gtk theme to take effect. Or use nwg-look utility to adjust GTK settings.
- If you opt for GTK themes, Bibata cursor was also downloaded in your system.
- You can also install your own dark and light themes and icons. Just ensure to rename the themes icons  with -Dark or -Light as this is the reference keyword that script is looking for if you want to utilize the dark / light transition script.

#### ♨️ Adjusting fonts sizes and font scaling including waybar fonts and kitty (terminal)
- nwg-look is a very good app. Use it to adjust your own preference. 
- for qt-apps, use qt5ct and/or qt6ct and kvantum
- HiDPI users, I suggest you do the following to have a better appearance.
- > adjust scaling according to your taste by editing `~/.config/hypr/UserConfigs/Monitors.conf`
- > adjust font size using nwg-look (GTK Settings)
- > You can tweak the fonts scaling in Font tab in nwg-look
- > Lastly, if desired, adjust waybar fonts sizes in `~/.config/waybar/styles/` . NOT the styles.css since that is only a symlink to the styles in waybar styles folder 
- to adjust Kitty fonts, edit `~/.config/kitty/kitty.conf`

#### ♨️ Keyboard shortcuts or customized Keybinds are broken! 
- copy over your previous Keybinds.conf from the hypr-backups in `~/.config/hypr/Userconfigs` 

#### ♨️ Background for rofi is not changing 
- This actually applies to multimonitor setup! I have designed that background will be pulled from `~/.cache/swww` first monitor. To fix, delete the files in `~/.cache/swww` and then reselect a new wallpaper either by `SUPER W` or `CTRL ALT W`.

#### ♨️ Pywal color changed on tty or kitty
- starting Hyprland-Dots v2.2, the tty and kitty pywal color change are disabled by default. 
- You can re-enable by editing `~/.config/kitty/kitty.conf` `~/.config/hypr/scripts/PywallSwww.sh` . At the bottom of the script, change to `wal -i $wallpaper_path` from `wal -i $wallpaper_path -s -t` .source [pywal](https://github.com/dylanaraps/pywal/wiki/Getting-Started).
- if you opted to install zsh, you can also edit the ~/.zshrc . re-enable the pywal part by deleting the # before (cat ~/.cache/wal/sequences &), cat ~/.cache/wal/sequences & source ~/.cache/wal/colors-tty.sh

#### ♨️ Automatic wallpaper change 
- By default, it is changing wallpaper every 30 mins. If you dont want that, you can edit `~.config/hypr/UserConfigs/Startup_Apps.conf`  with your favorite text editor or SUPER E , choose view Execs.conf . comment by adding # on exec-once = $SwwwRandom $WallpaperPath # random wallpaper switcher every 30 minutes. Reboot to take effect as logout does not work since the initial part of script (timer) is already loaded in system's memory
- From Hyprland-Dots v2.2, the Automatic wallpaper script will not refresh waybar anymore. Means the pywal colors on waybars wont take effect. To quickly apply the pywal colors on waybar, you can press `SUPER ALT R` to refresh it.

#### ♨️ Waybar modules are missing on some waybar layouts.
- Every waybar layouts are unique. You need to add manually or reorganize the waybar modules according to your preference.
- Make sure that once you do the changes, to rename the configs and styles. So you can easily copy over whenever there is an update.

#### ♨️ Dont like Rainbow borders?
- Simplest way is to delete `~/.config/hypr/UserScripts/RainbowBorders.sh`
- if not, edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` (Comment by adding # exec-once = $ScriptsDir/RainbowBorders.sh)
- You can also edit `~/.config/hypr/UserConfigs/UserSettings.conf` and delete `animation = borderangle...`

#### ♨️ colorful borders and just one simple border colors?
- edit `~/.config/hypr/UserConfigs/UserSettings.conf` . Note that by default is sourcing colors from pywal-colors. around line 8 delete or put # on `source = $HOME/.cache/wal.....`
- all the one with $color0-15 are from pywal-colors. Set colors how ever you want. [`Hyprland WIKI`](https://wiki.hyprland.org/Configuring/Variables)

#### ♨️ Annoying Refresh of waybars during automatic wallpaper change?
- ~~If you dont like the automatic refresh of waybar during automatic wallpaper change, you can edit ~/.config/hypr/scripts/WallpaperRandom.sh. Comment or delete pywal_refresh at beginning and $pywal_refresh close to bottom part (Above sleep $INTERVAL). Do note however that by deleting that part, the packages waybar, rofi, dunst, rainborders will be affected nor they wont be refreshed by new colors set by pywal. You can manually refresh with CTRL SHIFT W~~
- This behaviour is now disabled from Hyprland-Dots v2.2

#### ♨️ Don't like pokemon-colorscripts?
- you can uninstall it. For arch - sudo pacman -Rns pokemon-colorscripts-git & edit ~/.zshrc
- other distro. Navigate to your downloaded <distro>-Hyprland folder. look for pokemon-colorscripts. cd into it. chmod +x uninstall.sh , then ./uninstall.sh
- or if you just want to disable it, edit your ~/.zshrc . Comment out (#) the pokemon part.

#### ♨️ Dont like nano as Quick Editor for Super E (quick editor)
- edit ~/.config/hypr/UserScripts/QuickEdit.sh

#### 🔔 swaync no backlight
- you maybe dont have intel_backlight . Check [`HERE`](https://github.com/JaKooLit/Hyprland-Dots/issues/118)

#### 💻 Laptop, while lid was closed, whenever do changes on settings or automatic wallpaper change, the main laptop display woke's up or re-enabled.
- it is now offered as optional in v2.1.18 . See notes on Laptops.conf and LaptopDisplay.conf in `~/.config/hypr/UserConfigs/` )
- The reason being optional is that there is a CON for doing this. See NOTES in Laptops.conf
- or one solution if you have only 1 external monitor, is to just mirror your laptop display :)

#### 📽️ Screen Recording like OBS
- Install pipewire and OBS
- If OBS screenshare still does not work, you could try forcing to start the xdg-desktop-portal-hyprland. Edit (xdg-desktop-portal-hyprland) in `~/.config/hypr/UserConfigs/Startup_Apps.conf` Remove # before exec-once=$scriptsDir/PortalHyprland.sh . Logout and relogin

#### ⌨️ Added keybinds but does not work
- make sure that it does not conflict with other pre-defined keybinds in `~/.config/hypr/configs/Keybinds.conf`. If you think that I should change the pre-defined Keybinds due to conflict with i.e Global Shortcuts, let me know through github or on my Discord Server. Make sure to present a valid argument
- Starting v2.2.2 add your own keybinds in `~/.config/hypr/UserConfigs/UserKeybinds.conf`

#### 🎼 cava does not work
- unmute the mic

#### ⌛ Automatic Screenlock
- by default, it is configured that screen will lock in 15 mins. 
- if you dont want automatic screenlock, edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` line 38 `exec-once = swayidle -w timeout 900 '$lock'`
- Alternatively, activate the idle_inbitor on your waybar

#### ⌨️ Keyboard layout unset error
- This happens because when asked about your keyboard layout, you just answered y. 
- edit kb_layout in `~/.config/hypr/UserConfigs/UserSettings.conf` line 96 . Type in your proper kb_layout. i.e. us . Use command `localectl list-keymaps` . More info from here [`Arch Linux Wiki Keyboard Configuration`](https://wiki.archlinux.org/title/Linux_console/Keyboard_configuration)

#### 🐢 delayed launching of hyprlock (screen lock) 
- ~~the weather module on hyprlock gives about 3-5 seconds of delay.~~  fixed on Hyprland-Dots v2.2.11
- So you can delete that weather module on `~/.config/hypr/hyprlock.conf`

#### Wrong weather info on hyprlock (screen lock)
- Weather is based from your settings in `~/.config/hypr/UserScripts/Weather.sh` & `~/.config/hypr/UserScripts/Weather.py` Edit these two scripts for your location.
- See below



