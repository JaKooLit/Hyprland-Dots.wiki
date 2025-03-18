## 🖥️ Terminal (Kitty) & Oh my ZSH related questions

#### oh my zsh theme
- if you want to change the theme, select theme wanted from [THIS](https://github.com/ohmyzsh/ohmyzsh/wiki/themes)
- Apply using `SUPER SHIFT O` , select that theme and restart you terminal

#### to show both pokemon colorscripts and mini fastfetch
- edit ~/.zshrc , uncomment (remove #) on fastfetch line and comment #pokemon line
- if you want to have it both whenever you start your terminal, do not comment pokemon line

#### fastfetch
- read [HERE][https://github.com/fastfetch-cli/fastfetch?tab=readme-ov-file#customization]
- the config is located at `~/.config/fastfetch`

#### terminal is hidden after launching an app (useful when you are debugging)
- https://github.com/JaKooLit/Hyprland-Dots/discussions/617
- SUPER SHIFT E - User Settings
- under misc . you can ether comment `enable_swallow = true` or `swallow_regex = ^(kitty)$`
- Probably best to comment this `swallow_regex = ^(kitty)$` 

#### Changing kitty terminal to something else
- First, you need to implement [`THIS`](https://github.com/JaKooLit/Hyprland-Dots/commit/51b04af8b39201a86d1c095bde51d4019ccef796) commit in your KooL Hyprland Dots
- Change the default value of $term in `~/.config/hypr/UserConfigs/01-UserDefaults.conf`
- Refresh waybar and Hyprland with `SUPER ALT R`