### 💥 Backups Created starting Hyprland-Dots v2.2
- Starting v2.2, a more robust and better backup functionality introduce. It will now backup with timestamps. Make sure to check and clean-up the backups created in ~/Pictures and ~/.config (Especially the ~/Pictures/wallpapers-backups as this folder takes alot of space) before re-running either the distro-hyprland install scripts or Hyprland-Dots auto copy function.

### 🔣 $HOME/.cache folder
- careful when deleting contents of ~/.cache
- pywal use ~/.cache . If you have deleted ~/.cache , need to do the following:
- > wal -i <any wallpaper including path>
- > ln -sf "$HOME/.cache/wal/colors-rofi-dark.rasi" "$HOME/.config/rofi/pywal-color/pywal-theme.rasi"
- > type in tty $HOME/.config/hypr/scripts/SwitchKeyboardLayout.sh - This is to initial keyboard layout for waybar


### 🟩 🟩 FOr OpenSUSE TW
- OpenSUSE has the habit of installing EXTRA Unneeded STUFF during upgrade... if you ran an upgrade and if you noticed that there is an update on waybar, Opensuse will also install SWAY, SWAYBG, all apps related to SWAY.
- To stop that, remove waybar first (sudo zypper rm --clean-deps waybar) and then ran an upgrade. Before restart, reinstall waybar again (sudo zypper in --no-recommends waybar). If you dont add --no-recommends, it will install also sway.


### 💔💔 Debian / Ubuntu 22-April-2024
- Debian and Ubuntu are just slow to cope up with Hyprland development. That is why I will slow down in developing it and supporting it. From 22-April-2024, last Hyprland-Dots supported will be up to v2.2.6 only.