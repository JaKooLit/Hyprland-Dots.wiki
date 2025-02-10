## ❓ Some FAQ on KooL Hyprland-Dots
#### 👋 Welcome to my KooL's Dots FAQ, Tips and Tricks #

> [!TIP]
> Before changing any files or configuration, it is advisable to create a back-up. So you can easily revert back to original settings if things goes sideways.
- i.e. `cp fileName.conf fileName.bak`

#### ⌨️ KEYBINDS
<div align="right">
  <br>
  <a href="https://github.com/JaKooLit/Hyprland-Dots/wiki/Keybinds"><kbd> <br> KEYBINDS ⌨ <br> </kbd></a>
</div>

#### 😕 Hey Ja, Im confused, where to put settings since you have lots of source files in hyprland.conf
- Well as a start, if I put all the contents in one file, you will end up probably more than thousands of lines making it difficult to find which is which
- To make it simplier, I broke down the variables, settings, decorations, animations, etc into different files making it easier to file
- Oh to know which is which, I added some notes on hyprland.conf. But the file name should give you already a hint which is for. 
- For example, WindowRules.conf is for Window Rules ; UserAnimations.conf is for Animations. Keyword is there
- but, if you are still confused, you can just add last line in `~/.config/hypr/hyprland.conf` since hyprland is smart enough to load that especially if positioned last


## KooL HYPRLAND
#### 🙋 How to uninstall this 
- As stated on each readme on Distro-hyprland install scripts
> [!IMPORTANT]
> install a backup tool like `snapper` or `timeshift`. and Backup your system before installing hyprland using this script. This script does NOT include an uninstall of Hyprland packages

> [!NOTE]
> Main reason why I have not included an uninstall script is simple. Some packages maybe already installed on your system by default. If I create an uninstall script with packages that I have set to install, you may end up a unrecoverable system. 

#### 🎗️ KooL Hyprland configurations
  - *Hyprland* configuration files are in `~/.config/hypr/UserConfigs` with some settings `~/.config/hypr/configs` in  Can view using SUPER E (by default, will be opened with nano. You can edit default editor by editing `~/.config/hypr/scripts/QuickEdit.sh`
  - In Generaral, costumize your own dots in `~/.config/hypr/UserConfigs`
  - files located in this folder can be edited using editor of your choice.

#### ⁉️ After installing on Gnome or Plasma, after reboot, it starts Gnome, or Plasma not Hyprland.
- Disable auto-login and logout
- Choose Hyprland (NOT Hyprland-systemd) with either GDM or SDDM as shown below. If you don't have Hyprland in the option, Hyprland may not be installed properly. Check the install logs in the Distro-Hyprland/install-logs directory.  Rerun the install script `./install.sh` from the Distro-Hyprland install script you used to install Kool's Dots   e.g for Arch go to Arch-Hyprland/install-logs, or Debian-Hyprland/install-logs
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/FAQ/Login-GDM.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/FAQ/Login-SDDM.png" />
</p> 

#### 🖥️ Will it work on a VM, VMware, Virtualbox or any virtualization?
- It's Hit and Miss. However, if you decided to try, make sure you have 3D Acceleration enabled
- NOTE!!! VMware and Virtualbox have poor 3D acceleration support. 
- If you want to try in a VM, recommend it to try using QEMU with Libvirt. 
- Here are the list of libvirt clients which manages QEMU virtualization [Arch Wiki link](https://wiki.archlinux.org/title/Libvirt#Client) 

#### ♨️ How to add your own wallpaper
- Just add your wallpaper in ~/Pictures/wallpapers and choose it with SUPER W.

- Dark & Light wallpapers are placed in `~/Pictures/wallpapers/Dynamic-Wallpapers/`

#### 💻 Changing hyprlock default background
- By default, hyprlock background will NOT follow current wallpaper.
- To change hyprlock background, set a preferred wallpaper using `SUPER W`.
- Once wallpaper changed, do `SUPER SHIFT W`. 
  - Choose desired wallpaper effects. 
  - Select "No effect" to set the hyprlock background to match the current wallpaper. 

- To set another wallpaper, edit `~/.config/hypr/hyprlock.conf` . Look for path under background. Edit as desired. [`LINK for Configuring Hyprlock`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/)
- if you want to change the hyprlock background to follow current wallpaper, edit `~/.config/hypr/hyprlock.conf` change the line `path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_modified` to `path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_current` (this line will be added to v2.3.3)

#### ♨️ Automatic wallpaper change 
- Disabled by default from v2.2.13-1. You can re-enable it by editing it as shown below.
- By default, it is changing wallpaper every 30 mins. If you don't want that, you can edit `~.config/hypr/UserConfigs/Startup_Apps.conf`  with your favorite text editor or SUPER E , choose view Execs.conf . comment by adding # on exec-once = $SwwwRandom $WallpaperPath # random wallpaper switcher every 30 minutes. Reboot to take effect as logout does not work since the initial part of script (timer) is already loaded in system's memory
- From Hyprland-Dots v2.2, the Automatic wallpaper script will not refresh waybar anymore. Means the wallust colors on waybars wont take effect. To quickly apply the wallust colors on waybar, you can press `SUPER ALT R` to refresh it.

#### ♨️ Don't like Rainbow borders?
- KooL's Dots v2.3.4, rainbow colors will only be on active or focused window. If you wanted rainbow colors in all window as before, edit `~/.config/hypr/UserScripts/RainbowBorders.sh`
- KooL's Dots v2.3.1, will be offered as optional during copy / installation.
- Simplest way is to delete `~/.config/hypr/UserScripts/RainbowBorders.sh` 
- if you want to restore rainbow borders function, rename `~/.config/hypr/UserScripts/RainbowBorders.bak.sh` to `~/.config/hypr/UserScripts/RainbowBorders.sh` . Press `SUPER ALT R` to refresh and to take effect.

#### ♨️ Changing border colors and decorations?
- `SUPER E`  Decoration. 
- File to edit if you want to do it manually is `~/.config/hypr/UserConfigs/UserDecorationss.conf`
- Note that by default is sourcing colors from wallust. If you dont want the wallust color, around line 8 delete or put # on `source = $HOME/.config/hypr/wallust/wallust-hyprland.conf` . 
- all the one with $color0-15 are from wallust-colors. Set colors how ever you want. [`Hyprland WIKI`](https://wiki.hyprland.org/Configuring/Variables)

#### 🕷 Hyprland Animations
- starting Hyprland Dots v2.3.10, animation menu is introduced. `SUPER SHIFT A` default keybind
- You can add your own animations in `~/.config/hypr/animations/` Choose via `SUPER SHIFT A`
- You also edit `~/.config/hypr/UserConfigs/UserAnimations.conf` or `SUPER E Animations`. After you edit, you can copy in `~/.config/hypr/animations/` so you can load later on again fi desired.

## LOGIN MANAGERS - SDDM & GDM
#### 🖥️ If it goes back to log-in Manager after trying to Log in
- Check logs. Probably Hyprland or any other packages was not installed properly. Or if you are using a VM, See above
- You can also try to ran Hyprland manually. CTRL ALT F2 or F3, login as user. Once logged in, type Hyprland. If command not found, check installation log or you can re-run the install.sh script if some packages weren't installed.  Check the Distro-Hyprland/install-logs directory to see what packages failed to install.  E.g. For arch go to Arch-Hyprland/install-logs, or Debian-Hyprland/install-logs. 



#### ♨️ Don't like pokemon-colorscripts?
- you can uninstall it. For arch - `sudo pacman -Rns pokemon-colorscripts-git` & edit `~/.zshrc`
- other distro. Navigate to your downloaded <distro>-Hyprland folder. look for pokemon-colorscripts. cd into it. chmod +x uninstall.sh , then ./uninstall.sh
- or if you just want to disable it, edit your ~/.zshrc . Comment out (#) the pokemon part.

#### ♨️ Don't like nano or kitty for Quick Editor or `Super E`? (quick editor)
- Set your default EDITOR
- edit `~/.config/hypr/UserConfigs/ENVariables.conf` add `env = EDITOR, vim` (will be introduced in KooL's Dots v2.3.4 but disabled by default) 
- above sample is making `vim` as default editor
- Alternatively, edit `~/.config/hypr/UserScripts/QuickEdit.sh`

#### ♨️ Themes are broken when changing dark light or NO THEMES after installing even opted to install GTK Themes
- Check contents of ~.themes and ~.icons . If no contents, you can download from here [`GTK Themes & Icons Link`](https://github.com/JaKooLit/GTK-themes-icons)
- Press the dark light button on waybar "󰔎" to switch between dark or light and gtk theme to take effect. Or use nwg-look utility to adjust GTK settings.
- If you opt for GTK themes, Bibata cursor was also downloaded in your system.
- You can also install your own dark and light themes and icons. Just ensure to rename the themes icons  with -Dark or -Light as this is the reference keyword that script is looking for if you want to utilize the dark / light transition script.

#### 💅 Change or adjust cursors
- starting Hyprland-Dots v2.3.8, by default, if you opt for GTK theme, it will also default to Bibata Ice Cursor with hyprcursors.
- to change the cursor, download and extract a cursor to ~/.icons , set the cursor using `nwg-look` . If you have hyprcursor as well, edit `~/.config/hypr/UserConfigs/ENVariables.conf`, `env = HYPRCURSOR_THEME,Bibata-Modern-Ice and env = HYPRCURSOR_SIZE,24`
- see [`THIS LINK`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprcursor/) to Hyprland wiki regarding hyprcursor 

#### ♨️ Adjusting fonts sizes and font scaling including waybar fonts and kitty (terminal)
- nwg-look is a very good app. Use it to adjust your own preference. 
- for qt-apps, use qt5ct and/or qt6ct and kvantum
- HiDPI users, I suggest you do the following to have a better appearance.
- > adjust scaling according to your taste by editing `~/.config/hypr/UserConfigs/Monitors.conf`
- > adjust font size using nwg-look (GTK Settings)
- > You can tweak the fonts scaling in Font tab in nwg-look
- > Lastly, if desired, adjust waybar fonts sizes in `~/.config/waybar/styles/` . NOT the styles.css since that is only a symlink to the styles in waybar styles folder 
- to adjust Kitty fonts, edit `~/.config/kitty/kitty.conf`. 

#### ♨️ Keyboard shortcuts or customized Keybinds are broken! 
- copy over your previous Keybinds.conf from the hypr-backups in `~/.config/hypr/Userconfigs` 

#### ⌨ Keyboard switching issue for multiple keyboard layouts
- This [`POST`](https://github.com/JaKooLit/Hyprland-Dots/issues/422) maybe a fix

#### ♨️ Wallust color changed on tty or kitty
- starting Hyprland-Dots v2.2.11, the tty and kitty wallust color change are disabled by default. 
- by running wallust run /path/wallpaper, it will change the tty immediately. To make it permanent, edit `~/.config/kitty/kitty.conf` & `remove # on line #include kitty-colors.conf`
- to change tty colors after wallpaper change, edit the `~/.config/hypr/scripts/WallustSwww.sh` remove the -s in `wallust run "$wallpaper_path" -s &` (located at the end) 

#### ❔ Some packages are opening on a specific workspaces
- By default, some apps like discord, start and open on workspace 7. etc. You can change this behaviour by editing `~/.config/hypr/UserConfigs/WindowRules.conf` You will find a lines with `# windowrule v2 move to workspace` and `# windowrule v2 move to workspace (silent)` . Edit as per your preference
- or SUPER E choose window rules

#### 🔔 swaync no backlight
- you might not have intel_backlight installed. Check [`HERE`](https://github.com/JaKooLit/Hyprland-Dots/issues/118)

#### 💻 Laptops, when lids closed, after a settings or automatic wallpaper change, the laptop display wake's up or is re-enabled.
- Currently in v2.1.18 it's optional. 
- See notes on Laptops.conf and LaptopDisplay.conf in `~/.config/hypr/UserConfigs/` )
    - The reason being optional is that there is a CON for doing this.
    -  See NOTES in Laptops.conf for more information.
- One solution if you have an external monitor, mirror your laptop display to the external terminal :)

#### 📽️ Screen Recording like OBS
- Install pipewire and OBS
- If OBS screenshare still does not work, you could try forcing to start the xdg-desktop-portal-hyprland. 
   - Edit (xdg-desktop-portal-hyprland) in `~/.config/hypr/UserConfigs/Startup_Apps.conf` 
   - Remove # before exec-once=$scriptsDir/PortalHyprland.sh . Logout and relogin

#### ⌨️ Added keybinds but does not work
- Make sure that it does not conflict with other pre-defined keybinds in `~/.config/hypr/configs/Keybinds.conf`. 
- If you think that I should change the pre-defined Keybinds due to conflict with i.e Global Shortcuts, let me know through github or on my Discord Server. Make sure to present a valid argument
- Starting v2.2.2 add your own keybinds in `~/.config/hypr/UserConfigs/UserKeybinds.conf`

#### 🎼 Cava and Waybar Cava does not work
- Unmute the mic
- For Arch Linux and Arch Linux based distros, try switching over to `cava-git`

#### ⌛ Automatic Screenlock
- By default, it is configured that screen will lock in 10 mins.
   - To change this settings, edit `~/.config/hypr/hypridle.conf` 
- If you don't want automatic screenlocking, 
   - Edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` 
   - Comment out or delete line 38 `exec-once = hypridle -q`
   - Alternatively, activate the idle_inbitor on your waybar. Thats the `  `

#### ⌨️ Keyboard layout unset error
- This happens because when asked about your keyboard layout during copy / installation, you just answered y even detected layout is (unset) 
   - edit kb_layout in `~/.config/hypr/UserConfigs/UserSettings.conf` line 96. 
   - Type in your proper kb_layout. i.e. us . Use command `localectl list-keymaps`. 
   - More info from here [`Arch Linux Wiki Keyboard Configuration`](https://wiki.archlinux.org/title/Linux_console/Keyboard_configuration)

#### ⌨️ Keyboard layout switch.
- pls see this PR [`Pull Request #292`](https://github.com/JaKooLit/Hyprland-Dots/pull/292)
- a note from author ["If the layout in the waybar does not match the current keyboard layout, run: echo "us" > ~./.cache/kb_layout instead of "us", put the identifier of the current keyboard layout, for example "ru" or "en" or "ua", etc."]

#### 🐢 delayed launching of hyprlock (screen lock) 
- ~~the weather module on hyprlock gives about 3-5 seconds of delay.~~  fixed on Hyprland-Dots v2.2.11
- configuration of hyprlock is in `~/.config/hypr/hyprlock.conf`
[`hyprlock link`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/)

#### 🖕 Default rofi theme is messed up by Rofi Theme Selector
- edit `~/.config/rofi/config.rasi` and delete the last line 
- example `@theme "/usr/share/rofi/themes/xxxx.rasi"` DELETE this linee

#### 🆕 Rofi not getting auto focus, or some weird things going on with rofi 
- Make sure you installed the ROFI-WAYLAND. Rofi will work but you will have issues
- ROFI-wayland [`LINK`](https://github.com/lbonn/rofi)
- Note that rofi-wayland is compatible with x11 so you dont need to worry
- instruction how to remove and install of rofi-wayland are stated on the Readme's on Distro-Hyprland install scripts. Look at the known issues sections

#### 🫓 Flatpak apps not showing in rofi
- Try logging out and back in.
- [`THIS`](https://github.com/JaKooLit/Debian-Hyprland/issues/72#issuecomment-2118682548)  might help

#### 🔑 installed zsh but no autostart of Hyprland after login
- This was disabled a few days ago. (19 May 2024). This was because some users, after they used the Distro-Hyprland scripts with other DE (gnome-wayland or plasma-wayland), if they choose to login into gnome-wayland for example, Hyprland is starting. 
- to avoid this, I disabled it. You can re-enable again by editing `~/.zprofile` . Remove all the # on the first lines

#### ☀️ Cant control brightness of monitor on laptop
- This might work for you especially if you have nvidia [`LINK`](https://github.com/JaKooLit/Arch-Hyprland/issues/82#issuecomment-2129291707)
or this might help ['Arch Wiki Backlight'](https://wiki.archlinux.org/title/Backlight)

#### 🔣 waybar-cava broken
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Errors/waybar-caba.png" />

- This is because LANG on locale was not set. You can set your system locale by


edit `/etc/locale.conf` and add
``` 
LANG=en_US.UTF-8  
```

alternatively, run:

```
sudo localectl set-locale LANG=en_US.UTF-8
```

- set the `LANG=en_US.UTF-8` according to your locale. See this [`Arch Wiki`](https://wiki.archlinux.org/title/Locale#Setting_the_system_locale) . Note this wiki is applicable for any systemd distros

#### 🫢 waybar idle-inhibitor
- this one is mostly ask. [`LINK`](https://github.com/Alexays/Waybar/wiki/Module:-Idle-Inhibitor)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/FAQ/idle-inhibit.png" />
</p>

#### ©️ Force starting of xdg-desktop-portal-hyprland
- By default, it should be automatically started when needed.
- You can force start when starting your system
- `SUPER E` choose edit startup_apps
- uncomment the last part of that file (remove #) `exec-once = $scriptsDir/PortalHyprland.sh`

#### 😵‍💫 Don't like opacity? 
- SUPER E Decorations and Animations look for inactive_opacity change from 0.9 to 1.0. Or manually editing `~/.config/hypr/UserConfigs/UserDecorAnimation.conf`
- You can also disable the opacity per application via editing opacity on window rules `~/.config/hypr/UserConfigs/WindowRules.conf` or(`SUPER E - edit Window-Rules`)
- Or you can disable TEMPORARY the opacity of the active window with `SUPER ALT O`. Note that it is just temporary. Once your exit Hyprland with reboot or logout, window rule will take over over.

#### 💥 AGS Overview too wide or too small
- fixed by PR [`#434`](https://github.com/JaKooLit/Hyprland-Dots/pull/434)

#### 🗒️ Neovim error when opening via thunar
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Errors/error-nvim.png" /> 

- edit neovim.desktop either in `~/.local/share/applications or /usr/share/applications` 
```
Exec=kitty nvim %F
Terminal=false
```

#### ♨ Waybar CPU Showing Wrong Temperature 
- to change from deg C to deg F , edit the ~/.config/waybar/modules look for "temperature". Change the format to "format": "{temperatureF}°F {icon}",

- to fix the temperature if not showing correctly, edit the hwmon-path accordingly and/or thermal_zone in `~/.config/waybar/Modules`

- To list all the zone types, run 
```bash
 for i in /sys/class/thermal/thermal_zone*; do echo "$i: $(<$i/type)"; done
```

- If you don't have a thermal zone, another option is to use `sensors` to find preferred temperature source, then run
```bash
for i in /sys/class/hwmon/hwmon*/temp*_input; do echo "$(<$(dirname $i)/name): $(cat ${i%_*}_label 2>/dev/null || echo $(basename ${i%_*})) $(readlink -f $i)"; done 
```

- look for `K10temp` for AMD CPU and `coretemp` for Intel CPU's hen include it in `hwmon-path` variable.


#### 💢 zsh shell customization
- if you opt for zsh, you have access to customize your zsh
- keybind `super shift O` will pop up a menu for a premade zsh themes
- preview of these themes is on this [LINK](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes)

#### 💌 Kwallet related
- If you install alongside Plasma, you might get an issue with packages that uses kwallet
- From a [BLOG POST](https://blog.geoffcorey.com/hyprland-arch-linux/) by geoffcorey is a nice how to fix that issue


## 🎗️ WAYBAR or BAR
  > [!TIP]
  > Rename your waybar configs and styles that you have costumized so it wont be overwritten during upgrade

#### ♨️ Waybar modules are missing on some waybar layouts.
- Every waybar layouts are unique. You need to add manually or reorganize the waybar modules according to your preference.
- Make sure that once you do the changes, to rename the configs and styles. So you can easily copy over whenever there is an update.


  - waybar font too big or too small. Edit the font-size in waybar styles located in ~/.config/waybar/styles/ . By default, it is set to 97%. After adjusting the GTK font scaling to your liking, edit all the waybar styles. Reduce or increase according to your needs. NOTE that its on percent %. You can also change to px whichever suits you. Note: This corresponds well with nwg-look (GTK Settings). So suggest to adjust first your font settings using nwg-look. And then adjust the waybar.

  - if you want 12h format instead of 24H format, edit the ~/.config/waybar/modules look for clock. for 12h format, should be like %I:%M%P; for 24H format, %H:%M:%S.. ensure to disable one format by adding // before that line. For clock formatting, you can use website: https://help.gnome.org/users/gthumb/stable/gthumb-date-formats.html.en

  - NOTE!!! some waybars layouts have a separate modules baked into their respective configs (ie Peony, Chrysanthemum, Camelia, etc) and does not get all modules from main waybar modules file. Edit each configs accordingly to your liking (~/.config/waybar/configs)

  - Regarding the waybar keyboard module, If you want to add in different waybar layout, the module name is custom/keyboard. Kindly NOTE that this will read your kb_layout in your Settings.conf. to change kb_layout, add in your Settings.conf .... i.e. kb_layout=us,es,ru and then refresh waybar (SUPER ALT R), then you can change keyboard by left clicking the keyboard module.

  - unwanted waybar module:
    - Simplest is to edit `~/.config/waybar/modules` . Put // before or delete that module.
    - Or you dont really need to worry about since the modules not defined on waybar configs are not loaded.
    - So best and recommended to is to edit both the configs and styles that you prefer on configs and styles folder in  `~/.config/waybar` . Then simply load it. 

  > [!NOTE]
  > DO NOT edit directly the files `~/.config/waybar/config` and `~/.config/waybar/style.css` These two files are only symlinks to files in `~/.config/waybar/configs/` and `~/.config/waybar/styles/`

#### ➰ waybar customizations (Hyprland Workspaces)
  - plenty waybar hyprland/workspaces to choose from. Circle, Roman Number, Kanji pacman, and workspace number and icons. Assign accordingly on waybar configs of choice as per above. Check `~/.config/waybar/modules` for their modules names . i.e. `hyprland/workspaces#kanji`

#### 🏖️ Weather app related for Waybar and Hyprlock
- By default, Weather.sh is in use for weather module in waybar and so as data for hyprlock (lockscreen).
- To change between Weather.sh and Weather.py, edit `~/.config/waybar/ModulesCustom` locate `custom/weather` line 15. Remove // on `//"exec": "~/.config/hypr/UserScripts/Weather.py",` and put // on line `"exec": "~/.config/hypr/UserScripts/Weather.sh",` . SUPER ALT R to refresh waybar
- Weather.sh (Default weather app in waybar) edit `~/.config/hypr/UserScripts/Weather.sh` to add your city. Make sure a major city in your Area. Delete rbn folder in ~/.cache and refresh waybar, SUPER ALT R
- Starting from v2.2.10, the python based Weather script (`~/.config/hypr/UserScripts/Weather.py`) needs some tinkering on changing desired city. Explanation on how to add location is on the script

#### 🖼️ wallpaper / styling stuff
  - > CTRL    ALT     w       *wallpaper shuffle* (right click on wallpaper   waybar module)
  - > Super           w       *wallpaper select* (click on wallpaper waybar    module) add more wallpaper in ~/Pictures/wallpapers  
  - right click on update   waybar module  *wallpaper cycle using swww* 
  - for the wallpaper styles and configurations, you can watch my video about it *https://youtu.be/6ZGzOjMJBe4*
  - scripts for wallpaper stuff are located in *~/.config/hypr/UserScripts* file names  `WallpaperAutoChange.sh` `WallpaperSelect.sh` `WallpaperRandom.sh` `WallpaperEffects.sh`
  - if your wallpapers are on a different path, edit the scripts above.


#### 💻 Monitor, executables, keybindings, window rules, 
  - files are located in *~/.config/hypr/UserConfigs* . View with SUPER E
  - Keybindings file is located here *~/.config/hypr/UserConfigs/UserKeybinds.conf* & *~/.config/hypr/configs/Keybinds.conf*

#### 🎗️ clipboard manager (cliphist)
  - Super Alt V   *launch the rofi menu of clipboard manager* 
    - > click to select the clipboard. And paste as normal (CTRL V or right click menu)
    - > some additional actions at the clipboard manager entry (CTRL del or ALT del)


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
  - For QT Apps theming, use qt5ct, and/or qt6ct and Kvantum Manager. By default, the qt-theme (set using kvantum), is set to Catpuccin-Mocha theme. You can change the qt apps theme using kvantum-manager.


#### ⌨️ Keyboard passthrough for VM
  - kb_passthrough is disabled by default. To re-enable, edit `~/.config/hypr/UserConfigs/UserKeybinds.conf` At the bottom you will see the Keyboard passthrough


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
  - All configs are in  `~/.config/hypr/`. `hypridle.conf` and `hyprlock.conf` . Edit as you see fit for your needs 