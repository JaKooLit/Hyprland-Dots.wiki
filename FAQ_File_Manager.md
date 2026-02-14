## 🎗️ File Managers (Thunar, nautilus, dolphin etc)

#### 🗒️ Neovim error when opening via thunar
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Errors/error-nvim.png" /> 

- edit neovim.desktop either in `~/.local/share/applications or /usr/share/applications` 
```
Exec=kitty nvim %F
Terminal=false
```
