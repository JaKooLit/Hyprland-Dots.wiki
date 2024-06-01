> [!TIP]
> 🌐 Released version of this Hyprland-Dots are being pulled by these Hyprland-Install Scripts

- [Fedora-Linux](https://github.com/JaKooLit/Fedora-Hyprland)

- [Arch-Linux](https://github.com/JaKooLit/Arch-Hyprland)

- [OpenSUSE Tumbleweed](https://github.com/JaKooLit/OpenSuse-Hyprland)

- [Debian Trixie Linux](https://github.com/JaKooLit/Debian-Hyprland)

- [Ubuntu 24.04 LTS Linux](https://github.com/JaKooLit/Debian-Hyprland/tree/Ubuntu-24.04-LTS)

> [!NOTE]
> Ubuntu 24.04 LTS Project
- Just a small note regarding Ubuntu 24.04 - Hyprland project. This may not be updated as often as the Debian-Hyprland because history, LTS released version wont get much update on Hyprland depencies.

### 🔁 It is highly recommend, that in order to update to newer dot files (Hyprland-Dots), re-download and re-run the <distro>-Hyprland scripts above.
- This is because to ensure that apps / packages are properly installed. You will get the latest released version of the dotfiles.


> [!TIP]
> 🔣 Hyprland-Dots Related
> Below are for copying, and upgrading of KooL's dotfiles / configurations

## 🔔 Automatic copy of dotfiles / configurations
clone this repo by using git. Change directory, make executable and run the script
```bash
git clone --depth=1 https://github.com/JaKooLit/Hyprland-Dots.git
cd Hyprland-Dots
```

After cloning and CD into Hyprland-Dots
to copy from upstream (pre-release)
```bash
chmod +x copy.sh
./copy.sh
```
to copy from releases (stable)
```bash
chmod +x release.sh
./release.sh
```

to have a guided upgrade (experimental) 
```bash
chmod +x upgrade.sh
./upgrade.sh
```
> [!NOTE]
> The upgrade function script has exclusion folders
- For example, ~/.config/hypr/UserConfigs and UserScripts are excluded. Use the upgrade.sh with caution

#### 🗒️ Manual copy (not recommended for newbies) as I may have missed something

- Backup your existing folders in ~/.config (advisable)
- copy all contents of configs into ~/.config, overwriting all
- copy contents of wallpapers into ~/Pictures/wallpapers/ (create wallpapers folder if required)
- make the Hyprland scripts executable 
```bash
chmod +x $HOME/.config/hypr/scripts/*
```
- Make sure to execute initial symlinks else dunst, rofi and waybar will fail to launch
```bash
ln -sf "$HOME/.config/waybar/configs/<any waybar config of choice>" "$HOME/.config/waybar/config"
ln -sf "$HOME/.config/waybar/style/<any waybar style of choice>" "$HOME/.config/waybar/style.css"
```
- NOTE: for the above commands, you should navigate in waybar configs & styles directories and choose layout and styles of choice. YOu can symlink any of the configs and styles of choice.

- after that initialize wallust with
```wallust run path/wallpaper```

### 💔 Updating dots
>[!NOTE]
> Be sure to check the created the backup folders in ~/Pictures and ~/.config and delete as required. Hyprland-Dots v2.2 creates a backup whenever you ran either copy.sh or release.sh or even the distro-Hyprland install scripts 

- at the moment, to update dots is to ran the automatic copy of dots (see above)
- after copy, log-out/log-in and then restore some settings from the created -backup folders in ~/.config/ . Previous ~/Pictures/wallpapers are also being backed up with file wallpapers-backup


### Development Branch
- If you want to see the what is upcoming or participate in enhancing the dots
```bash
git clone --depth=1 -b development https://github.com/JaKooLit/Hyprland-Dots.git ~/Hyprland-Dots-development
cd Hyprland-Dots-development
chmod +× copy.sh
./copy.sh
```

- The development branch is use for PR, new features, etc, to test before pushing to main branch
