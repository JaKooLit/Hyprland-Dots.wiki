## 🎗️ Rofi Launcher related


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
- [`THIS`](https://github.com/LinuxBeginnings/Debian-Hyprland/issues/72#issuecomment-2118682548)  might help


