### How to change wallpaper
- Just add your wallpaper in ~/Pictures/wallpapers and choose it with SUPER W. 
- However, do note that automatic wallpaper change still in effect by default. See below for disabling the automatic wallpaper change
- If you want to change and make it permanent, edit the ~/.config/hypr/configs/Execs.conf . You will see the note I placed "persistent" wallpaper
- Dark Light wallpapers are placed in ~/Pictures/wallpapers/Dynamic-Wallpapers/

### Rofi themes error on start
- Some users reported that they are getting rofi-theme error after upgrade like [THIS](https://github.com/JaKooLit/screenshots/blob/main/Errors/rofi-theme-error.jpg). Inorder to fix that open tty ( SUPER Enter) and execute this command 
```bash
ln -sf "$HOME/.cache/wal/colors-rofi-dark.rasi" "$HOME/.config/rofi/pywal-color/pywal-theme.rasi"
```

### Getting some errors on configs (red colored mark on top) after update,
- This is is mostly for Arch Linux users. The Arch has NEVER updated their hyprland package [Hyprland-Arch](https://archlinux.org/packages/extra/x86_64/hyprland/). Up to this moment, its already 2 months since they have not updated. To correct this, install hyprland-git (yay or paru -S hyprland-git)


### Themes are broken when changing dark light or NO THEMES after installing even opted to install GTK Themes
- Ensure you have Tokyo Night Dark and Light themes installed and Tokyo Night SE icons or adjust the Dark Light script located in ~/.config/hypr/scripts/DarkLight.sh
- Press the dark light button on waybar "" to switch between dark or light and gtk theme to take effect. Or use nwg-look utility to adjust GTK settings.
- If you opt for GTK themes, Bibata cursor was also downloaded in your system but not applied. use nwg-look to apply it.!


### Adjusting fonts sizes and font scaling 
- nwg-look is a very good app. Use it to adjust your own preference

### Keyboard shortcuts or customized Keybinds are broken! 
- Just copy over your previous Keybinds.conf from the hypr-backup in ~/.config/


### Background for rofi is not changing 
- This actually applies to multimonitor setup! I have designed that background will be pulled from ~/.cache/swww first monitor. To fix, delete the files in ~/.cache/swww and then reselect a new wallpaper either by SUPER W or CTRL ALT W.


### Pywal color changed on tty or kitty
- if you dont want tty (kitty) to change color during wallpaper changed, edit ~/.config/hypr/PywalSwww.sh. At the bottom of the script, change `wal -i $wallpaper_path` to `wal -s $wallpaper_path -s -t` that will skip the changing color of your opened tty. source [pywal](https://github.com/dylanaraps/pywal/wiki/Getting-Started)
- kittt config is located at ~/.config/kitty/ . Remember to edit as well.


### How to disable automatic wallpaper change? 
- By default, it is changing wallpaper every 5 mins. If you dont want that, you can edit ~/.config/hypr/configs/Execs.conf with your favorite editor or SUPER E , choose view Execs.conf . comment by adding # on exec-once = $SwwwRandom $WallpaperPath # random wallpaper switcher every 5 minutes. Reboot to take effect as logout does not work since the initial part of script (timer) is already loaded in system's memory


### Waybar modules are missing on some waybar layouts.
- Every waybar layouts are unique. You need to add manually or reorganize the waybar modules according to your preference.