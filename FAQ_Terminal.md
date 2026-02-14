## 🖥️ Terminal (Kitty) & Oh my ZSH related questions

#### 🎨 oh my zsh theme
- if you want to change the theme, select theme wanted from [THIS](https://github.com/ohmyzsh/ohmyzsh/wiki/themes)
- Apply using `SUPER SHIFT O` , select that theme and restart you terminal

#### 🤖 to show both pokemon colorscripts and mini fastfetch
- edit ~/.zshrc , uncomment (remove #) on fastfetch line and comment #pokemon line
- if you want to have it both whenever you start your terminal, do not comment pokemon line

#### 💨 fastfetch
- read [HERE][https://github.com/fastfetch-cli/fastfetch?tab=readme-ov-file#customization]
- the config is located at `~/.config/fastfetch`

#### 🤖 Changing kitty terminal to something else
- NOTE: This will be implemented on KooL Hyprland Dots v2.3.15
- First, you need to implement/Change [`THIS`](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/51b04af8b39201a86d1c095bde51d4019ccef796) commit in your KooL Hyprland Dots
- Change the default value of $term in `~/.config/hypr/UserConfigs/01-UserDefaults.conf`
- Refresh waybar and Hyprland with `SUPER ALT R`


#### 🕳 Animated Cursor on Kitty
- Was recently added feature
- To disable, edit `~.config/kitty/kitty.conf` remove or add # on line cursor_trails 1

#### 🐾 Kitty terminal themes
- SUPER Shit E - Kitty Terminal Theme
- Choose and Enter to preview, CTRL S to apply the theme selected