## This is where I will put the notable updates 👏🏼 and some "Breaking Changes" 😡 

## v2.3.12 (development)
- added nwg-displays to handle monitor configuration
- improved copy.sh: will restore automatically previous wallpaper
- improved copy.sh: will restore unique waybar styles and configs created in their respective directories. (This is only done if user chose to overwrite waybar directory of course). Well atleast it will try to. It is very inconsistent on my test. Sometimes it does restore sometimes it does not.
- added an option to create and save `Monitor Profiles`.

#### expanded functionality of `SUPER SHIFT E`
- Choosing Hyprland Animations
- Choosing Rofi Themes
- Choosing Monitor Profiles
- Added the `Search Keybinds` function

#### Not really breaking but something worth to mention
- If you are just updating the Dots, you need the following:
- `nwg-displays` - for Monitor Configurations
- `Victor Mono Font` - for new hyplock look
- `Fantas Sans Mono Nerd Font` - for Kitty 


## v2.3.11 
#### Keybinds changes:
- SUPER E - Launch file manager (Thunar) - (previous SUPER T)
- SUPER SHIFT E - Quick Settings - (Previous SUPER E)
- SUPER CTRL ALT B - hide / unhide waybar - (previous SUPER B)
- SUPER SHIFT O - toggle BLUR settings - (previously SUPER SHIFT B)
- SUPER SHIFT F - Fullscreen - (Previous SUPER F)
- SUPER ALT SPACEBAR toggle float (all window) - (Previous SUPER ALT F)
- SUPER SPACEBAR toggle Float (single window) - (Previous SUPER SHIFT F)

#### New Keybinds
- SUPER B - Launch default browser.
- SUPER CTRL R - Launch rofi menu theme
- SUPER CTRL SHIFT R - Launch modified Rofi Theme Selector

### 🥳 NOTABLE UPDATES / CHANGES 🥂
- Variety of ROFI THEMES 
- Can change rofi themes with Rofi-Theme-Selector or
- SUPER CTRL R (preferred). Will explain on youtube video why it is preferred
- SUPER CTRL SHIFT R (preferred). modified Rofi Theme Selector

- Introduction of KooL's Dots notification. Added beside swaync waybar module group. In this way, it will check first for update with user's choice and up to user to proceed with update or not.

- minor breaking changes. New wallpaper menu needs package `bc` to calculate for icon size. If you are facing issue, install `bc` . See [THIS ISSUE](https://github.com/JaKooLit/Hyprland-Dots/issues/562)

- Move some keybinds from `~/.config/hypr/configs/keybinds.conf` into `~/.config/hypr/UserConfigs/UserKeybiinds.conf`

- [Youtube Video Presenting new version](https://youtu.be/Vft48floYyM?si=hfIpJHQ6jRqYDy3v) 