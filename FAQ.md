## ❓ Some FAQ on Ja's Hyprland-Dots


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

#### ♨️ Dont like nano or kitty for Quick Editor or `Super E`? (quick editor)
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

#### Wrong weather info on waybar & hyprlock (screen lock)
- Weather on hyprlock and waybar is based on your settings in `~/.config/hypr/UserScripts/Weather.sh` & `~/.config/hypr/UserScripts/Weather.py` Edit these two scripts for your location. You can only use either but not both.
- For waybar see [`here`](https://github.com/JaKooLit/Hyprland-Dots/wiki/TIPS#%EF%B8%8F-waybar-customizations)