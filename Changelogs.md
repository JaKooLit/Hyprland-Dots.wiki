[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.17-development)](https://git.io/typing-svg)

> What's new? & changes

- initial waybar style updated / changed to [EXTRA] Neon Circuit
- added keybinds (UserKeybinds.conf) Move current workspaces to monitors (left right up or down) - NOTE that I have added F9, F10 F11 and F12 as default keybinds. It is on UserKeybinds.conf
-

> MR's

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.16)](https://git.io/typing-svg)

> What's new? & changes

- introduction of quickshell (alternative to AGS overview)
- adjusted copy.sh to for new quickshell
- disabled explicit_sync by default
- Added battery info on Hyprlock (only for laptop)
- Added hyprpicker in waybar. However, not planning to add hyprpicker in the packages to install
- Improved response for monitor brightness script
- adjusted copy.sh to work with simple_sddm_2
- integrated wallust color for SDDM theme simple_sddm_2
- improved rofi theme selector (added preview)
- improved rofi waybar style and configs selector script. 👉 this sign means it is style or config which is currently symlinked and in use
-

> MR's

- added hyprlock battery information to hyprlock. Thanks to @aditya-an1l [MR #705](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/705)
- quickshell config. Huge Thanks to Kiran @SherLock707 [MR #737](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/737)
- improved drop down terminal to behave like pyprland. Huge Thanks to Kira @SherLock707 [MR #723](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/723)
- Added Romanian, Russian and Ukrainian translation for Readme file. Thanks to @CristianSw [MR #729](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/729)
- Added hyprpicker in waybar. Thanks to @IT-ess [MR #675](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/675)
- Improve monitor brightness control response?. Thanks to @lonerOrz [MR #750](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/750)
- Improve rofi theme selector, adding preview. Huge thanks to @tnfru [MR #741](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/741)
- Improved Waybar Style and Layout scripts. Thanks to @jteijema [MR #771](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/771)
-

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.15)](https://git.io/typing-svg)

> What's new?

- added mpvpaper support. See [`HERE`](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/631#issuecomment-2727228118)
- Added `WindowRules-new.conf` in preparation for deprecation of windowrule v2
- Added `WaybarScripts.sh` Waybar modules can use the default terminal set in `~/.config/hypr/UserConfigs/01-UserDefaults.conf`
- Added Kitty Themes selector from downloaded theme from [`HERE`](https://github.com/dexpota/kitty-themes). Added in KooL Hyprland Settings `SUPER SHIFT E`
- Note regarding the kitty themes selector. You MUST replace kitty config dir. There are lines needed in kitty.conf and themes are in that directory.
- `Kool Hyprland Settings` updated due to these "expansions"
- moved `Kitty-wallust-colors`to kitty themes. User's can easily switch themes by choosing `01-Wallust` on kitty-themes-selector.
- adjusted copy.sh to work with some shell like fish
- updated hyprlock configs - Repositioned and resize keyboard layouts

> MR's

- added video wallpaper preview for the Wallpaper Menu. Thanks to @lonerOrz [MR #637](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/637)
- added wl-copy to swappy. Thanks to @Dolbaeb777K [MR #641](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/641)
- added German README translation. Thanks to @mio-dokuhaki and his friend [MR #640](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/640)
- added Keyboard Layout on hyprland. Thanks to @vailrahmatulin [MR #661](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/661)
- Weather.py bug fix. Thanks to @mio-dokuhaki [MR #663](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/663)
- Hyprpolkit bug fix. Thanks to @running4ever [MR #670](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/670)
- Screenshot.sh bug fix. Thanks to @69MichelleDB [MR #680](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/680)
- Roribeats.sh additional stop music function. Thanks to Mtp81 [MR #691](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/691)
- Waybar bug fix - correct week no.s . Thank to @Urkrathos [MR #693](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/693)
- Better Kitty theme switcher. Thanks to @tnfru [MR #694](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/694)
- Weather.sh minor bug fix. Thanks to @ItsChoudhry [MR #689](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/689Main t)

> Thanks to these beautiful people for donating / sponsoring for the past months

- EdvardMajakari (Kofi)
- ThreeFatPandas (Kofi)
- Wan.w (Buymecoffee)
- ChrisPaine (Buymecoffee)
- BrunoCorreia (Buymecoffee)

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.14)](https://git.io/typing-svg)

- default rofi style is Style-4 . You can change to a new rofi theme with `SUPER CTL R` or `SUPER CTRL SHIFT R`
- dropped pyprland in favor of Hyprland built in tool.
- dopping pyprland means I will not include anymore in the list of packages to install and I will not include in the backup process.
- Previous pyprland `SUPER Z` zoom will be removed as well.
- Desktop zoom or magnifier will now be `SUPER ALT mouse middle scroll up or down` so yeah keybind change :)
- drop down terminal will still be `SUPER SHIFT Return` but to exit the drop down terminal is `SUPER Q` or by typing `exit`
- added `waybar style [Extra] Neon Cicuit`
- expanded KooL Settings Rofi menu - added Dark Light theme switcher
- expanded KooL Settings Rofi menu - added Gamemode
- expanded KooL Settings Rofi menu - added User-Defaults
- expanded KooL Settings Rofi menu - added nwg-look, qt6ct & qt5ct on KooL Hyprland Settings.
- added `cursor_trail 1` to kitty.conf.
- edited Dark-Light.sh to not close kitty during theme switch
- added tooltip on mpris, updated waybar 0-ja-0 layout
- added [Extra] ML4W waybar starter style
- hardware_cursor is disabled if nvidia gpu detected

- User Settings changes: ~/.config/hypr/UserConfigs/UserSettings.conf
- NOTE: may affect some packages behaviour like pyprland
- misc:enable_swallow = off
- touchpad:natural_scroll = true

- Along with this release will be uninstall script on `Distro-Hyprland install scripts`. Mind you that this could make your system unstable.
- You are given choices which packages to uninstall and configs to remove.

> fixes / done from issues & discussions

- Fixed some UserSettings.conf variables. [ISSUE #623](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/623)

> MR's

- Japanese Readme Translation. Huge thanks to @mio-dokuhaki [`MR #622`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/622)
- Added some icons on waybar workspaces#rw. Thanks to @brockar [`NR #628`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/628)

> Thanks to these beautiful people for donating / sponsoring for the past months

- Pain (Ko-Fi - Monthly)
- skarpass (Kofi)
- yeonatan (buy me coffee)
- solomon (buy me coffee)
- lurifos (Ko-Fi)
- dwilliams (Ddubs) (Ko-Fi)
- zotrix (Ko-Fi)

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.13)](https://git.io/typing-svg)

- HEADS up some minor keybinds and script change (not really)
- The KooL Hyprland Settings Menu (SUPER SHIFT E) is moved into scripts directory. This is because I will expand this at later stage.
- Keybinds remain unchanged by it is now added in `default keybinds.conf`, taken out from `UserKeybinds.conf`
- Introduction of `01-UserDefaults.conf` file on UserConfigs, for users to state their default terminal, file manager including search engine. The file `~/.config/hypr/UserConfigs/01-UserDefaults.conf` have some added comments so even a 5 yrs old kid can understand.
- copy.sh is modified to offer restore of `01-UserDefaults.conf`
- Added Prismatic Glow Waybar Style
- Added Top and Bot, Summit split v2 waybar layout
- Adjusted Select Wallpaper and effects yad notification for SDDM setter to avoid multiple yad notifications
- reduced yad timeout for applying SDDM background to 5 secs from 10 secs
- updated startup_apps.conf. remove & on most of the startup
- corrected some items in hyprlock.conf
- added gamemode on KooDotSettings-Menu
- added Rofi Style 15 - solarized theme
- Added a universal Distro-Hyprland install script on Dots, which will clone and download appropriate Distros. See README for details

> Thanks to these beautiful people for donating / sponsoring for the past months

- Pain (Ko-Fi - Monthly)
- skarpass (Kofi)
- yeonatan (buy me coffee)
- solomon (buy me coffee)
- lurifos (Ko-Fi)
- dwilliams (Ddubs) (Ko-Fi)

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.12)](https://git.io/typing-svg)

> What's new?

- Hyprlock removal of the picture, move down the date and added some other fonts as well
<p align="left">
    <img align="center" width="75%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.12/screenlock1.png" />

- improvement of aesthetics for the rofi-wallpaper menu
<p align="left">
    <img align="center" width="75%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.12/rofi-wallpaper2.png" />

- 28-Feb-205 returned old wlogout styte. >1080p
<p align="left">
    <img align="center" width="75%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.12/>1080p.png" />

- 28-Feb-205 returned old wlogout styte. <1080p
<p align="left">
    <img align="center" width="75%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.12/<1080p.png" />

- added some waybar styles and layouts
- rofi themes and configs tweaked
- added rofi-vertical
- featuring rofi style 9 for this release. A modified version of rofi style provided by @lonerOrz
- added nwg-displays to handle monitor configuration ( you need to install nwg-displays)
- added an option to create and save `Monitor Profiles`.
- added UserModules in waybar. Basically this is where users add their own waybar modules. copy.sh will restore this file so it is paramount that it should not be renamed
- can now change the kb_layout (if you have more than 1 kb_layout set of course) even on screenlocked (hyprlock)
- Default weather provider is now the python based since it is now getting user location automatically thanks to latest MR.
- improved copy.sh: will restore automatically previous wallpaper
- improved copy.sh: will restore unique waybar styles and configs created in their respective directories. (This is only done if user chose to overwrite waybar directory of course). NOTE: User need to choose waybar styles and layouts before running copy.sh. This is to refresh the symlinks
- improved copy.sh: will restore unique rofi themes in ~/.config/rofi/themes. So you can load again your own rofi themes

#### expanded functionality of `SUPER SHIFT E`

- Choosing Hyprland Animations
- Choosing Rofi Themes
- Choosing Monitor Profiles
- Added the `Search Keybinds` function

last minute push after publish [YT video](https://youtu.be/oBJb1qMNKY0?si=seepWXfIj0kVIMdv)

- added rofi shared-fonts.rasi and will be restored when running copy.sh. Basically this is where you can change fonts and sizes
- This mean that all rofi themes are altered. But should not affect much by setting a global font
- added rofi style 14
- added yad timeout of 10secs for setting the sddm background

> fixes / done from issues & discussions

- added an option to create and save `Monitor Profiles`
- Fixed SDDM setting of background from v2.3.11. Thanks to skarpass from Discord for the idea. Kindly note SDDM wallpaper background is ONLY supported for Sequoia_2 theme which I set to install, if you opted to install SDDM theme
- Fixed pixelated wallpaper on wallpaper menu for lower resolutions. [ISSUE #589](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/589)
- added initial prompts to release.sh and upgrade.sh scripts [DISCUSSION #573](https://github.com/LinuxBeginnings/Hyprland-Dots/discussions/573)

> MR's

- auto location detection of Weather.py . Thanks to @brockar for this [`MR #574`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/574)
- added a limit of 30fps for waybar-cava.sh as it helps reducing cpu usage. Thanks to @dwilliams62 for [`MR #587`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/587) and idea from @Packss [Enhancement Request](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/586)

> Thanks to these beautiful people for donating / sponsoring for the past months

- Pain (Ko-Fi - Monthly)
- skarpass (Kofi)
- yeonatan (buy me coffee)
- solomon (buy me coffee)
- lurifos (Ko-Fi)

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=22&pause=1000&color=F7077E&width=435&lines=v2.3.11)](https://git.io/typing-svg)

> What's new?

- new Rofi Themes. Can now use Rofi-Theme-Selector or very own cooked script with Keybind `SUPER CTRL R` to change rofi theme so easily
- Introduction of KooL's Dots notification. Added beside swaync waybar module group. In this way, it will check first for update with user's choice and up to user to proceed with update or not.
- added `TOP - Simpliest waybar layout`
- updated wallpaper rofi-menu. Idea from @Abhra00. Note it requires package `bc`
- Move some keybinds from `~/.config/hypr/configs/keybinds.conf` into `~/.config/hypr/UserConfigs/UserKeybiinds.conf`

> MR's

- added -L on find command on some scripts [`MR #553`](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/553)
- new waybar style Chroma Tally v2. Thanks to @prateekshukla1108 for this [`MR #555`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/555)

> Keybinds changes:

#### Changes on keybinds

- SUPER E - Launch file manager (Thunar) - (previous SUPER T)
- SUPER SHIFT E - Quick Settings - (Previous SUPER E)
- SUPER CTRL ALT B - hide / unhide waybar - (previous SUPER B)
- SUPER SHIFT O - toggle BLUR settings - (previously SUPER SHIFT B)
- SUPER SHIFT F - Fullscreen - (Previous SUPER F)
- SUPER ALT SPACEBAR toggle float (all window) - (Previous SUPER ALT F)
- SUPER SPACEBAR toggle Float (single window) - (Previous SUPER SHIFT F)

#### New Keybinds

- SUPER B - Launch default browser.
- SUPER CTRL R - Launch rofi menu theme (modified {NOT REALLY} Rofi-Theme-Selector)

> Thanks to these beautiful people for donating / sponsoring for the past months

- Pain (Ko-Fi - Monthly)
- skarpass (Kofi)
- yeonatan (buy me coffee)
- solomon (buy me coffee)

### [Youtube Video Presenting KooL Hyprland v2.3.11](https://youtu.be/Vft48floYyM?si=hfIpJHQ6jRqYDy3v)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.10
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> What's new?

- added animations menu via rofi `SUPER SHIFT A` is the default keybinds. - Collected animations from different hyprland users
- added waybar workspaces normal numbers with 10 workspaces as persistent
- added waybar style `[EXTRA] Modern Combined - Transparent` , `[EXTRA] Modern Combined` & `[DARK] Gold Eclipse`
- rofi beats updated
- added waybar default v5
- default waybar style will be `[Extra] Modern-Combined - Transparent.css`
- added own's (daily usage) waybar config
- tweaked some color codings of copy.sh for better visibility during installation
- updated wallpaper scripts to accept more images supported by swww
- hyprlock default image now is the default wallpaper.
- remove the Settings.conf in `~/.config/hypr/configs` and move the contents in `~/.config/hypr/hyprland.conf`
- Added some descriptions on source files in `~/.config/hypr/hyprland.conf` as some users are just confused where to put what. Complaining that how would they know that `WindowRules.conf` file is for `Window Rules` ?????
- added support to use current wallpaper as background for SDDM log in manager (NOTE: Requires new SDDM theme sequoia but renamed as sequoia_2). Kindly install using the `install-scripts/sddm.sh` on Distro-Hyprland install scripts

> Changes / Updates:

- new default wallpaper
- added waybar styles and configs.
- clean up some waybar styles extra modules junks
- updated & cleaned up windowrules.conf

> fixes / done from issues & discussions

- fixes NixOS to load GTK settings at initial boot.
- WaybarCustom modules fix!!! Not anymore hard coded to firefox and thunar but instead it will open your default file manager and default web browser. Still hard coded to kitty though 😜

> Distro-Hyprland install scripts changes

- Arch, Fedora, OpenSUSE, Debian and Ubuntu Linux distros huge improvements. The installation Output progress installation with bouncing balls.
<p align="left">
    <img align="center" width="75%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.10/progress-installer.png" />

- added some coloring
- new sddm log-in manager sequoia
<p align="left">
    <img align="center" width="45%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.10/sddm1.png" />
    <img align="center" width="45%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/2.3.10/sddm2.png" />

> MR's:

- Windowrules fixes and new 'negative:' Thanks to @darkeddie [`MR #535`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/535)
- Idea: Organise apps under tags. Thanks to @darkeddie [`MR #536`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/536)

> Thanks to these beautiful people for donating / sponsoring for the past 4 months

- Pain (Ko-Fi - Monthly)
- Milan (Ko-Fi - Monthly)
- Mikel (Ko-Fi)
- ddubs (Ko-Fi)
- Lumipyry (Ko-Fi)
- Ichfeis (Github)
- frankperrakis (Github)
- Chromeghost (Buy me coffee)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.9
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- added hyprland-qt-support (as per wiki)
- added betterbird on windowrules, ags icom, workspace rw
- Searchable keybinds correction. Pressing `SUPER SHIFT K` again will close rofi
- added CachyOS browsers on workspace waybar and window rules
- tweaked refresh.sh cause wallust color does not apply to waybar sometimes
- tweaked initial-boot.sh - dark theme was not loaded since it is not available at the GTK-themes-icons repo
- some changes on scripts which depends on rofi. Downside is only way to close the rofi is pressing esc button. However, you can execute immediately the script. ie., rofi menu is opened, by pressing Super W, it will execute wallpaper menu immediately.
- added `hyprpolkitagent` support
- some scripts are tweaked to get a better notification
- Rofi changed font to Jetbrains Mono Nerd font from fira code and some minor tweaks
- some settings from `UserSettings.conf` are moved to `DecorAnimations.conf`
- adjusted some waybar style fonts
- minor hyprlock colors update
- Separated vertical waybar modules
- added waybar style Latte-Wallust v2 (continous bar)

> fixes / done from issues & discussions

- fixed switching of multiple keyboard layout [Fix](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/issues/33)

> MR's

- Improved screenshot notifications. Thanks to @SherLock707 [`MR #515`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/515)

> changes on my distro-hyprland install scripts which pull this repo (only major changes)

- switched to final version of ags v1 (v1.9.0)
- switched default oh-my-zsh styles to `funky`
- added some modified fastfetch-compact logo as per distro

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.8
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- updated copy.sh to choose less than 1440p from =< 1080p to cover anything less than 1440p monitor resolutions
- updated copy.sh - fix multiple copying of config/hypr directory which prompts to restore some User configurations
- updated copy.sh - added hyprcursor version of Bibata Ice Cursor. NOTE. You need to download the bibata hyprcursor version from https://github.com/LinuxBeginnings/GTK-themes-icons/blob/main/icon/Bibata-Modern-Ice.zip
- moved / added the power-profiles-daemon waybar module to mobo / mobo drawer
- by default, high resolution and high refresh rate are enabled by default
- some changes on default UserSettings.conf
- kvantum color scheme changes
- Updated `copy.sh` to offer restoration of all files in `UserConfigs.conf` - NOTE: A caveat! You need to manage the changes yourself
- added 2 waybar styles. Adopted from ML4W; `ML4W modern and ML4W modern mixed`
- Minor update on Rofi Beats - added station
- updated copy.sh to offer some User Scripts restoration when running copy.sh
- waybar "sleek" config tweaked
- tweaks on keybinds (added some names) to make it easier to search using rofi
- added waybar style - catpuccin frappe
- Some rofi tweaks
- fix waybar-wallust colors not applying
- battery not charging waybar animation changes to reduce cpu usage as per wiki
- disabled `env = LIBGL_ALWAYS_SOFTWARE,1` for a VM install since on my test, hyprland is crashing

> Thanks to these beautiful people for donating / sponsoring for the past 3 months

- Pain (Ko-Fi - Monthly)
- Milan (Ko-Fi - Monthly)
- Mikel (Ko-Fi)
- ddubs (Ko-Fi)
- Lumipyry (Ko-Fi)
- Ichfeis (Github)
- frankperrakis (Github)
- Chromeghost (Buy me coffee)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.7
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- hyprland-workspace#rw update
- initial wallpaper, waybar style changed
- small tweak on wallust.toml
- minor tweak rofi design
- nvim will not be offered to be copied anymore. However, nvim config remains on config
- minor tweaks on workspaces#rw
- added mate-polkit agent (polkit-gnome is not available for fedora 41)
- Waybar Overhaul - Introducing Default v4 module, with app drawer function. Custom, Groups are taken out from the main waybar modules. Note: App drawer is only enabled on Waybar default v4. You can add into your favorite waybar layout.
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.3.7/app-drawer.png" />

- minor hyprlock color adjustments
- added functionality on copy.sh to check if either neovim or vim is installed and offer it to make as default editor
- added functionality on copy.sh to offer restoration on some conf from hypr
- added functionality on copy.sh for config clean up if detected to have more than 1 backup configs
- new Keyboard shortcut - SUPER SHIFT K, to launch searchable keybinds which uses rofi. Can also be launch via right click on Hint Button.
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.3.7/Searchable-Keybinds.jpg" />

- added togglesplit. `Super Shift I` - Thanks to @dwilliams62
- added new waybar design - `[Colorful] Oglo Chicklets`
- change default shadow border colors
- some minor updates on hyprland settings and Wallpaper scripts to make it work with swww-git

> fixes / done from issues & discussions

- added thorium-browser window rules [Enhancement #448](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/448)
- wallust not generating monochrome wallpapers [Discussion #450](https://github.com/LinuxBeginnings/Hyprland-Dots/discussions/450)
- wallust colors target file changed [Enhancement #474](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/448)
- added a fix for WallustSwww.sh for swww-git version.

> MR's

- Added RGB bordered waybar style. Thanks to @0xl30 [`MR #465`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/465)
- Added some icons for the workspaces#rw. Thanks to @brockar [`MR #478`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/478)
- Move of shadown variable. Thanks to @ThaSioul [`MR #483`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/483)

> Thanks to these beautiful people for donating / sponsoring for the past 2 months

- Pain (Ko-Fi - Monthly)
- Milan (Ko-Fi - Monthly)
- Mikel (Ko-Fi)
- ddubs (Ko-Fi)
- Lumipyry (Ko-Fi)
- Ichfeis (Github)
- frankperrakis (Github)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.6, v2.3.6-1, v2.3.6-2
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- Separated waybar workspaces modules to "shorten" a bit the main waybar modules file
- some wallust templates updates
- workspaces animation now enabled.
- rofi compact.rasi enabled scroll bar by default
- waybar module inihibitor have now tooltip. However, custom-hypridle module still there for killing hypridle instead
- new default wallpaper
- wlogout script minor tweak
- explicit sync will not be disabled anymore if nvidia is detected
- env = GDK_SCALE,1 will be enabled by default
- minor change on rofi theming

> fixes from issues:

- updated swaync icon disappearing [`issue #435`](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/435)

> MR's

- AGS overview respect monitor scale. Huge Thanks to @threehymns [`MR #434`](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/434)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.5
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- added org.mozilla.firefox into waybar module workspaces#rw since fedora decided to name it like that (phew)
- minor waybar [TOP]-minimal - Long tweak
- added keep aspect ration for PIP window rule

> fixes from issues:

- updated switchkeyboard layout [`issue #422`](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/422)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.4
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- animations: - Smoother animation
- Decoration and Animations are on different file (UserDecorAnimations.conf)
- fix cycle window when on group mode
- minor update rofi-beats
- disabled rainbow colors in inactive window. Rainbow colors only appears on active or focused window
- small addition to ENVariables.conf. Adding default editor (note: disabled by default)
- return of background opacity on kitty.conf
- added in gamemode to disable opacity
- enhanced rofi-emoji. now with extra emojis
- new rofi menu layout / design
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.3.4/rofi-menu.png" />

> fixes from issues:

- Laptop.conf mistypo fix [issue #412](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/412)
- Screenshot area error [isse 415](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/415)

> MR's

- window-rules: add zen browser and missioncenter. Thanks to @JohnRTitor [#413](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/413)
- added New Waybar config and Style `[TOP] Everforest and [Extra] EverForest` - Thanks to @MID3EE-ARCH [#417](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/417)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.3
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- disabled background opacity on kitty config and let hyprland deal with background opacity via window rules
- added SUPER ALT O to disable opacity to an active window
- UserSettings.conf adjust for -git version? general: sensitivity and apply_sens_to_raw (to be verified) 18-Aug-2024
- added line for hyprlock config to choose current wallpaper option.
- updated windowrule for ROG Control Center

> MR's

- added kitty-dropterm in waybar taskbar ignored list Thanks to @asunekants [#407](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/407)
- nvim config double synchornization. Thanks to @MID3EE-ARCH [#408](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/408)

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.2
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

> Changes / Updates:

- updated and added some wallpaper effects
- Some script/code cleanups
- Update WallpaperSelect.sh to handle file name spaces
- setting up no hardware cursors if nvidia detected
- reduced font size for kitty if user chose <1080p resolution during installation
- windowrules config cleanup
- disabled no_direct_scanout [commit](https://github.com/hyprwm/Hyprland/commit/640d1618519d42dd592f7af5e9984ad52eb8b820)
- added env LIBGL_ALWAYS_SOFTWARE for software Mesa rendering and will be automatically activated if attempts to install on a VM
- added hyprlock config for =< 1080p resolutions
- adjusted wallust.toml for changes on wallust 3.0

> fixes from issues:

- updated PortalHyprland.sh [issue #393](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/393)
- Hyprlock fix for Debian [Commit](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/6b29fc5d1e802563a036da9eab187b27c0f17db5)
- Fixed Random wallpaper on SUPER W not updating/refreshing wallust colors [issue #397](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/397)

> MR

- Fix bug Weather.py reversed min/max temps. Thanks to @alzalia1 [#383](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/383)
- Updated Quick Edit to use $EDITOR. Thanks to @ningen [#386](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/386)
- Some windowsrules addition and clean up. Thanks to @JohnRTitor [#389](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/389)
- Added some neovim configuration. Thanks to @Fernu292 [#380](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/380)
- small fix waybar update integration for Arch. Thanks to @ElectroPerf [#377](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/377)
- Monitors.conf documentation update. Thanks to @AstralCookie [#381](https://github.com/LinuxBeginnings/Hyprland-Dots/pull/381)

> Thanks to these beautiful people for donating / sponsoring

- @milankozlovic
- @Spuxy

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.1 + v2.3.1-1
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

- Rofi beats improvement thanks to @LamidoKing
- small adjustment on Gamemode.sh (swww breaking wallpaper)
- Small improvement to Brightness.sh (backlight) thanks to @Eccys
- Added a image preview on random for wallpaper script. thanks to @Eccys
- added thorium browser in WindowRules.conf
- copy.sh adjustment. To highlight keyboard layout and to disable Rainbow Borders or not.
- updated rofi-beats stations
- Hyprlock tweaks and adjustments
- Wlogout icons tweaks

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
	v2.3.0
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Objects/Toolbox.webp" alt="Sparkles" width="24" height="24" />
</h3>

- Quick edit (SUPER E) - change view to edit
- new_status=master added on Hyprland settings
- cursor section added on UserSettings.conf
- Some adjustment for cursor section. Same time copy.sh was adjusted
- added Libva ENV for nvidia
- updated fastfetch config
- updated waybar module network speed to bytes/s from bits/s

### v2.2.14

- Added mp4 support for Rofi Beats
- waybar style tweaks
- Added a kill PID (SUPER SHIFT Q) - this kills the active window
- Added a variable for the QuickEdit.sh (SUPER E) to easily change a default editor. By default still nano
- Kitty terminal background is now included in the dark-light theme switcher. (need to close and open kitty to take effect)
- copy.sh behaviour change. More robust for (unset) keyboard layout. NixOS set up properly (Polkit) :)
- Updated Touchpad disabling script and configs
- Update rofi beats to select user's choice thanks to @dazWiLLiE
- Disable pyprland for Debian/ubuntu. This is via checking if dpkg is present

### v2.2.13

- some updates on WindowRules.conf
- updated media keybinds so will still work even lockscreen is active
- Change backup behaviour of copy.sh to prevent creating multiple backups for wallpapers directory. Will create only 1 backup
- remove WLR_NO_HARDWARE_CURSORS for nvidia (deprecated) - See [`NVIDIA`](https://wiki.hyprland.org/Nvidia/) - option still there and will activate if VM detected.
- added cursor section on Hyprland Settings `~/.config/hypr/UserConfigs/UserSettings.conf`
- added hyprcursor support through cursor section above
  > [!NOTE]
  > cursor and hyprcursor only for Hyprland v0.41.0 and newer
- added GDK_scale on ENVariables.conf (disabled by default. Useful for those who use monitor-scaling)
- added waybar style - Wallust Box style
- corrected waybar module hyprland/workspaces#rw to not show special
- copy.sh; wallpaper wont be backup anymore but rather just overwrite existing wallpapers
- added error sound if screenshot is not saved
- Added wallpaper effects. Inspired from ML4W - Super Shift W keybind. Below are some samples.
- More wallpaper effects contributed. Thanks to @S4NKALP
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.13/Effects.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.13/Effects1.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.13/Effects2.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.13/Effects3.png" />

### v2.2.12

- some updates on WindowRules.conf
- Dwindle Layout is now default layout
- some animation changes
- Waybar configs and styles (some) are tweaked. Added New Config (TOP - Simple) and [Wallust-Bordered] Chroma Simple Style. Added workspace#rw on waybar module bank.
- Introducing group waybar modules and added power-profiles-daemon. Note that installation of power-profiles-daemon will be only offered to asus laptops. I cant add to all since it conflicts with TLP, CPU-Auto-frequency etc.
- Rofi beats can now play shuffle local music. Thanks to @darkeddie
- Rofi configs tweaked / cleaned up
- Change on the wallpaper menu, which can now detect the wallpapers inside wallpapers directory i.e. Dynamic Wallpapers. Animation changes to "any" swww mode instead of just slide
- switching keyboard layout fixed. Thanks to @vailrahmatulin . Note, the keybind was changed as well. See new keybinds in ~/.config/hypr/UserConfigs/UserKeybinds.conf. Obviously this is only for multiple kb layout users
- default blur increased to 6 from 5
- small tweak of AGS Overview. Thanks to @SherLock707
- added Rofi-Calc - Based on qalculate-gtk. Thanks to @JosephArmas
- added fastfetch config. Note, Debian / Ubuntu users, you need to download and install from Fastfetch github page
- added a compact fastfetch config. Thanks to @JohnRTitor. Can invoke the compact config by `fastfetch --config ~/.config/fastfetch/config-compact.jsonc` or can be `alias cfastfetch="fastfetch --config ~/.config/fastfetch/config-compact.jsonc"` on your ~/.bashrc or ~/.zshrc

### v2.2.11

- small tweak on WindowRules.conf
- fixed hyprlock delay due to weather. thanks to @SherLock707
- couple of typo and bug fixes
- Wlogout.sh tweaked for higher resolutions (4K) & 1080p
- some waybar style and module tweaks and re-organized
- added new waybar style Wallust - Transparent background
- added new waybar style - Dark Latte-Wallust combined. thanks to @mannatsingh for the design
- updated rofisearch script to close rofi when toggled
- Rofi configs tweaking to accomodate lower resolutions
- Rofi Beats can play local music. thanks to @Linxford. Need to tweak though as it wont continously play to next music file
- disabled silent moving of thunar to workspace 3. But can still enable in `~/.config/hypr/UserConfigs/WindowRules.conf`
- moving to wallust from pywal. NOTE you need v3 of wallust or the dev branch. wallust stable V2.10 wont work
- Wallpaper Scripts updated (random, select and automatic change) will only set wallpaper on FOCUSED monitor only. NOTE: you need awk for it to work

https://github.com/LinuxBeginnings/Hyprland-Dots/assets/85185940/6e5701f3-ffbc-404b-8898-2ad32e4d3769

- ags overview powered by aylur's gtk shell. Huge thanks to @SherLock707
<p align="center">
   <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.11/ags.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.11/ags.png" />

### v2.2.10

- xwayland fix for pywal. Thanks to @Dreded
- small update on windowrule - floating thunar dialogs
- added WorkspaceRules.Conf - to assign workspace rules, ie, assigning specific workspace into a certain monitors
- rofi configs cleaned up. thanks to @KKV9
- added pyprland plugin (Desktop Zoom & Drop down terminal) thanks to @JohnRTitor
- Disable Super Key only to launch rofi..It starting to get annoying :) . Still you can enable in `~/.config/hypr/UserConfigs/UserKeybinds.conf`
- updated weather app (python based) for waybar. Although not enabled by default
- new rofi themes credit to @zDyanTB Copied some his rofi themes :)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.10/rof5.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.10/rofi6.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.10/rofi7.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.10/rofi8.png" />

### v2.2.9

- updated waybar style half moon to be part of Dark waybar styles
- small hyprlock config update (grace period to 0)
- moving of Sounds.sh from UserScripts to scripts.
- some small tweaks of the configs
- updated rofi beats

### v2.2.8

- Introducing hypridle and hyprlock. Thanks to @SherLock707 for the initial config
- updated initial_boot.sh
- added half-moon waybar style - NOTE: This waybar style is only for some waybar configs
- added to choose wether wanted a 12H format style. thanks to @dhelgerson for the initial PR
- minor changes on rofibeats.sh

### v2.2.7

- rofi emoji script fix
- volume script fix incrementing twice when unmuting using volume keys.
- increase volume to max 150%. Thanks to @Sipper1236
- fix waybar clock vertical module
- added some common apps for transparency and float mode
- fix Sounds.sh for Nixos
- use switch keyboard layout using switchxkblayout
- replace swww init with swww-daemon --format xrgb as a temporary work around
- added mauve style waybar thanks to @CelestiaKai
- Make rofi quickedit.sh case insensitive. Thanks to @LeventKaanOguz
- Added a google search through rofi

### v2.2.6

- Change keybind for Keyboard layout switching. (SHIFT ALT_L) Shift and Left Alt key
- fixed comment's extra #. Credit to @Ryuuyas
- Switched kvantum and qt apps dark and light themes from Tokyo-Night to Catppuccin-Mocha and Catppuccin-Latte. Credit to @prasanthrangan since I have copied the kvantum themes, qt5ct and qt6ct colors from his amazing hyprdots
- Fixed workspace switching keybind with better compatibility with various keyboard layouts.

### v2.2.5

- Added sound effect for volume and screenshot (thanks to @KKV9)
- Fixed wallpaper settings for a valid monitor (thanks to @xdonu2x)
- Fixed WaybarCava.sh (thanks to @ppfloydde)
- remove extra # to correct latest hyprland update errors

### v2.2.4

- Introduced upgrade.sh (it uses rsync)
- Enhance Logging of Copy.sh to easy debugging if things go side-ways
- swaync color fix
- Fixed rofi themes settings. Thin black line border around main rofi windows
- small padding adjustment on rofi main config rasi
- Enhanced clipboard manager (CTL del to del entry, ALT del to carry out cliphist wipe)
- Fixed cava waybar input
- Fixed cava creating multiple instances
- updated rofi beats to kill mpv instead of -f http

### v2.2.3

- Some keybinds changes. Like Rofi beats is now super shift M, SUPER ALT L for changing layout.. etc etc.. be sure to check the updated Hints and of course keybinds.
- Added custom waybar module called cava_mviz
- ~~Start to work on upgrade script to only not touch UserConfigs and UserScripts directory inside hypr directory~~
- Upgrade script will be offered in v2.2.4 as small re-constructing about UserConfigs and UserCripts directory.
- Some scripts are moved into UserScripts since this are the things that probably users needed to edit. Like weather location, or rofi-beats stations.. etc etc
- slight adjustment on copy.sh to use localectl first then setxkbmap if localectl not available for auto detect kb_layout
- small adjustment on wlogout for 4k Monitor
- wallpaper rofi menu (screenshot of it)
<p align="center">
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.3/wallpaper_menu.png" />

### v2.2.2

- Screenshot active window (ALT PrintScr)
- Cleaned up keybinds. Removal of all the vim style functions
- Added window mode in rofi menu
- Restructure of Hypr directory in ~/.config/hypr to prepare for future upgrade plans
- Added templates for contributing, bug report, etc
- change of default wallpaper and waybar style
- implementating swaync in favor of dunst (Sceenshot below)
<p align="center">
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2.2/v2.2.2.png" />

### v2.2.1

- Readme updated to avoid confusion between copy, install, upgrade
- moved network speed waybar module on default layouts to not interfere with tray due to constant changing of values
- Added Tokyo-Day kvantum theme app
- updated DarkLight.sh script to include QT apps in Dark/Light switching
- Initial boot behaviour change. It is now moved at the bottom part of Execs.conf to execute as last part
- updated dunst (small tweak)
- added opacity for brave and obs-studio and some other apps
- wallpaper animation on WallpaperSelect.sh tweaked abit; animation switched to wipe
- Updated btop.conf to set the default theme to take from ~/.config/btop/themes
- Cleaned up and Reorganized Keybinds.conf and Laptops.conf
- waybar related tweaks
- > Tweaked some waybar styles
- > waybar modules tweaked / updated, added some tooltips
- New features added. Change Oh-my-zsh theme menu (SUPER SHIFT O) Thanks to @hyprhex
- Random wallpaper changer (CTRL ALT W) will also now search wallpaper inside Dynamic-Wallpapers directory, Dark and Light wallpapers
- Disabled keyboard passthrough by default. Will add in tips section how to re-enable

### v2.2 , v2.2-1, v2.2-2

- some keybinds were updated
- > Waybar Styles - SUPER CTRL B
- > Waybar Layouts - SUPER ALT B
- > Waybar, dunst, rofi reload - SUPER ALT R
- > Switchkeyboard layout - SUPER ALT K
- > keyboard passthrough - SUPER ALT P
- minor tweak on keybinds.conf to align with new rofi theme
- rofi background made a bit darker (dark mode)
- minor tweak and clean up on ~/.config/hypr/Execs.conf. At the bottom of Execs.conf are placed the disabled by default but available
- Here are the startup behaviours disabled by default but available:
- > wlsunset - automatic gamma adjustment depending on time
- > force start of xdg-desktop-portal-hyprland
- > screenlock with sleep / suspend
- small color tweak on swaylock colors
- copy.sh offers a more robust and a better backup functionality. Make sure to check the backups created in ~/.config and ~/Pictures as I have now set to create a backup depending on day and time of running the scripts. Delete as required else you will end up with lots of backups, especially the wallpapers before running the copy.sh or when re-running the <distro>-Hyprland install scripts.
- dunst configuration deprecated configs cleaned up
- Waybars configs and styles changes:
- > Major rename of waybar configs (easy to understand)
- > Major rename of waybar styles (easy to identify)
- Optimized Dark Light Function. DarkLight switch will now change the waybar theme as well depending on the mode. Not only that, dark light will search ~/.themes and ~/.icons and will apply either dark or light accordingly. The waybar style should have a [Light] or [Dark] in the beginning so Dark Light script will detect.
- Automatic wallpaper change is now set to not refresh waybar to avoid annoyance :) Waybar can be refresh with SUPER ALT R.
- Added ChangeBlur keybinds (Super Shift B), same updated in Keyhints.sh (Super H)
- Increased Default Blur Settings
- Tweaked and Cleaned up scripts, some small tweak only like adding a bell icon
- > Gamemode toggle (Super Shift G) will now reload previous wallpaper once back to normal modified
- > if volume and mic is muted, will now unmute speaker and mic if changing volume
- > volume notification is more accurate :) ie, reporting as muted once reaches 0%
- By default, the pywal color changes on tty including kitty are now disabled by default. They can be re-enabled if desired
- Added new waybar styles (Aurora Blossom, Aurora, Simple Style)
<p align="center">
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2/waybar.png" /> 
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2/waybar2.png" />
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2/waybar3.png" />

- rofi main config theme changed
<p align="center">
    <img align="center" width="50%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.2/rofi.png" />

### v2.1.19

- tweaked some rofi configs
- improved RofiBeats.sh - Online music script. So users can easily edit to their liking
- Major Rename on some waybar styles and layouts incorporating my avatar :)
- added 2 new waybar layouts (ClassySleek Top and Bottom) and Waybar Syles Combining Pywal and Catppuccin Latte hence the word Fusion ;)
- minor tweak on copy.sh
- some new waybar screenshots
<p align="center">
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.19/waybar.png" /> <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.19/waybar1.png" />   
    <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.19/waybar2.png" /> <img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.19/waybar3.png" />

### v2.1.18

- small tweak on main config rofi
- added LaptopDisplay.conf - This is useful for laptops. It is disabled by default. See the notes on Laptops.conf and LaptopDisplay.conf in ~/.config/hypr/configs
- Tweaked Chrysanthemum waybar backlight. So it will be universal and not intel specific only
- added waybar module mpris. Thanks for the idea @S4NKALP (old users, install mpv-mpris, for new users, mpv-mpris is included as optional on the distro-hyprland install script)
- removal of adding user in input group. See https://github.com/LinuxBeginnings/Hyprland-Dots/issues/58
- Adding of user in input group are now offered as optional in distro-hyprland scripts.
- Added new keybind (SUPER ALT K) to switch kb layout. NOTE! This is only applicable to those have more than 1 kb_layout set in their kb_layout in Settings.conf (located in ~/.config/hypr/configs)
- Exchanged keybinds (SUPER SHIFT 1...10) are now to move windows to workspace + follow
- Exchanged keybinds (SUPER CTRL 1....10) are now to move windows to workspace silent
- rofi launcher now run,drun, and filebrowser. See updated Keybinds.conf
- added qt6ct configuration
- change behaviour of initial boot file. It will now attempt to apply GTK dark theme, icon and cursor theme by default
- found a small typo error on rofi-waybar config. (surprised rofi still worked though) :) Anyway, corrected and now its fine

- wallpaper effects changes

  > 1.) Wallpaper Select - switched to swww any effects
  > 2.) Random wallpaper (CTRL ALT 2) - switched to swww random effects
  > 3.) Automatic wallpaper - Increased to 30 mins cycle, switched to swww imple effects

- pokemon on <distro-hyprland> install scripts but only optional and for zsh only .... for now

### v2.1.17

- change keybinds hyprctl reload to SUPER SHIFT R
- added function to disable autoreload (by default, hyprctl reload is enabled). See FAQ for some details why need to add this. [`Link`](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/4.-FAQ#-laptop-while-lid-was-closed-whenever-do-changes-on-settings-or-automatic-wallpaper-change-the-main-laptop-display-wokes-up-or-re-enabled)
- Change initial boot behaviour... Forcing a single wallpaper to load initially. (Will change every major release :). This time would be the anime-girl-abyss :)
- Script will now detect if desktop or any other machines and will symlink the proper waybar layout. to have a better initial waybar config
- fix Wlogout scaling issue. (4k monitor owners, need your feedback)
- adjusted some borders for some waybar styles (Monochrome Contrast and Manifest)
- added a new waybar module (take note that this will be only available in Default (Def for laptops) waybar layouts.) If you want to add in different waybar layout, the module name is custom/keyboard. Kindly NOTE that this will read your `kb_layout` in your Settings.conf. to change kb_layout, add in your `Settings.conf` .... i.e. kb_layout=us,es,ru and then refresh waybar (CTRL ALT R), then you can change keyboard by left clicking the keyboard module.

<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.17/KB_layout.png" />

### v2.1.16

- final theming of pywal-wlogout. The first one is for 720p or 900p or 768p resolution. Rest is one line menu.... Unfortunately, I cant upscale my monitor so I only guess settings for 4k
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.16/720p.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.16/1080p.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.16/1440p.png" />

### v2.1.15

- returning wlogout due to theming issues on rofi-power

### v2.1.14

- added kvantum and qt5ct for qt-apps theming.

### v2.1.13

- some new waybar modules themes (idle-inhibitor,backlight)
- made all rofi configs in fixed px rather than % which causes sometimes to have offset wallpaper background
- added waybar pywal-simple
- added option to download additional wallpapers
- cava-pywal (note: needed to re-ran cava after every wallpaper change)
- rofi themes changes (on all). See some of the themes
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.13/rofi1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.13/rofi-music.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.13/rofi-power.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.13/rofi-waybar.png" />

### v2.1.12

- clean up waybar Layout (peony)
- edited copy.sh to have Simple-L TOP and Chroma Tally waybar configs and styles as default for a much cleaner look :)
- rofi power moved to the right for a much cleaner look
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.12/rofi-power.png" />

- a possible fix on the restart of rainbow borders
- rofi background not changing fixed

### v2.1.11

- Dunst pywal
- Waybar styles (removal of margins, adjust some paddings, etc)
- waybar configs (small tweaks on some)
- added Highway dark and light wallpapers
- screenlock to engage after 15mins of inactivity. Reduces from 20mins
- updated installation of dots. By default now that if nvidia gpu is detected, 3 ENV_variables will be enabled
- major renaming of waybar styles and have added some waybar styles.
- current active wallpaper will be the default swaylock (lockscreen) background!
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.11/swaylock.png" />

- major fix / adjustments of waybar css. Vertical layout styles are now better :)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.11/waybar.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.11/waybar2.png" />

### v2.1.10

- mostly clean up / rewriting of scripts / and configs
- added new-wallaper (Anime-girl by Abyss)
- Random wallpaper auto change now increased timing to change every 15 mins

### v.2.1.9

- Changelogs now every released only and not on dates where made changes
- Added Fira Code Medium for Dunst
- Corrected Dark Light script (small mistake)
- changes of border and shadow colors based on pywal. As a result, the catppuccin themes have been dropped.
- Rofi-Power menu has been introduced. Thanks to @darkeddie
- Wlogout configs removed
- Clean up of scripts
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/v2.1.9/rofipower.png" />

### 23-Nov-2023

- Dark rofi theme enhanced
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi5.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi-light1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-23-11-23/rofi-light2.png" />

- more rofi screenshots [`Link`](https://github.com/LinuxBeginnings/screenshots/tree/main/Changelogs-Screenshots/rofi-23-11-23)

- Notes if manual upgrading.. To enable the semi transparent on the rofi themes, you need to copy the wal directory into your ~/.config . After that, choose wallpaper.. and once you relaunch rofi, you will get the semi-transparent.

- network speed waybar indicator module created called network#speed. NOTE!!!! that this is only available in Default layout! If you require on other layout, just add network#speed on which layout you wanted to appear
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/network-speed.png" />

### 22-Nov-2023

- Removal of unnecessary margins on waybar styles which causes misalignments of waybar modules in vertical layout
- fixed alignment of backlight module in vertical waybar layout

### 21-Nov-2023

- added a small file in ~/.config/hypr/ to indicate the version number. (Note that this will always be higher than the released version)

### 20-Nov-2023

- added Rose-Pine waybar style
- Officially moved Changelogs into WIKI
- waybar styles are tweaked

### 19-Nov-2023

- Created a wiki page to utilize a centralized tips and FAQ. And also to not over populate Readme page
- Tweaks on rofi themes
- Move distro installation of dots to releases instead of upstream
- samples of rofi-themes
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi2.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi4.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/rofi-19-11-23/rofi6.png" />

- more rofi screenshots [`Link`](https://github.com/LinuxBeginnings/screenshots/tree/main/Changelogs-Screenshots/rofi-19-11-23)

### 16-Nov-2023

- added function to download from releases only and not from upstream repo

```bash
chmod +x release.sh
./release.sh
```

- changes on keybinds. Sorry but as usual, you can always change to your liking. - keybinds are also updated in the KeyBinds help (SUPER H)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/16-11-2023-KeyBinds.png" />

### 15-Nov-2023

- edited pywal.css waybar style.
- waybar configs and styles renamed.
- removed / added wallpaper
- dropped support for waybar layouts (gnome,plasma,all-sides)
- added new waybar flavours and design - huge credit to @Krautt
- some waybar layouts/styles does not really play well on vertical layout. Will find a fix in the future
- some new waybar screenshots. These are only few. You can MIX and MATCH however you prefer
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar1.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar2.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar3.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/waybar/waybar4.png" />

- for more waybar screenshots, check [`Link`](https://github.com/LinuxBeginnings/screenshots/tree/main/Hyprland-V2-Screenshots/waybar)

### 13-Nov-2023

- created a separated conf for Laptop (Laptops.conf) in ~/.config/hyp/configs . This was mostly from Keybinds.conf. This is just to easily identity for laptop Keybinds specific.

### 12-Nov-2023

- added monitor resolution for better rofi appearance
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/12-11-2023-resolution.png" />

### 11-Nov-2023

- Cleanup / renaming of waybar styles and layouts for human readable output
- added Catppuccin Mocha and Latte waybar themes
- Scripts and rofi adjustments in line with waybar cleaning and renaming
- Dark Light function wont change waybar style anymore. However, if Catpuccin waybar themes is in use, color will change according :)
- Drop support for "mauve" waybar style.. I think nobody is using it anyway :)
- Added random wallpaper switcher every 5 minutes. can adjust the timer by editing ~/.config/hypr/scripts/RandomWallpaper.sh. Wallpapers path can be adjust in ~/.config/hypr/configs/Execs.conf

### 10-Nov-2023

- Waybar styles menu. (SUPER SHIFT W) Thanks to @Krautt
- added different styles of hyprland/workspaces
- Some changes on waybar modules
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/10-11-2023.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/10-11-2023-waybar-buttons.png" />

- added additional informations on HINTS! (SUPER H)
- added ricing tips (checkout Readme)
- renamed waybar styles

### 08-Nov-2023

- some small tweak... I have made some small note on Wlogout.sh located in ~/.config/hypr/scripts . This is to adjust for screen resolution.

### 06-Nov-2023

- Hyprland-Dots-v2 Featuring rofi, kitty and pywal and adding Hint Button to Assist new users
- Screenshots
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/General/pywal-kitty.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/General/Rofi-Dark.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/General/Different-Waybar-Layouts.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-V2-Screenshots/General/Hint.png" />

- More Screenshots can be viewed here
  -Hyprland-Dots-v2 Changes [`Link`](https://github.com/LinuxBeginnings/screenshots/tree/main/Hyprland-V2-Screenshots/General)

### 04-Nov-2023

- Various clean up scripts (change all to !#/bin/bash shebangs) except pythons!
- Tweaked abit Wofi Beats (SUPER CTRL S) to have a better notification
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/04-11-2023-WofiBeats.png" />

- Returning wlogout and removing the previous logout menu (WofiPower.sh). Can be launch by pressing power button on waybar or (keybinds) CTRL ALT P
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/04-11-2023-wlogout.png" />


### 28-Oct-2023

- Various fixes / cleanup on waybar and modules
- added simple layout 2 (can be summoned with SUPER ALT W)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/28-10-23-Simple2Layout.png" />

### 26-Oct-2023

- Automatic nvidia gpu detection and setting WLR_NO_CURSORS of ENVariables.conf automatically

### 24-Oct-2023

- fix lots of waybar stylings
- introducing waybar separators (only in default)
<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/24-10-2-23-waybar-separator.png" />

### 22 Oct 2023

- initial commit
- adding some waybar layouts (Super Alt W). YOu can also choose colors of your waybar panels (Super Shift W)

#### 📷 Screenshots of changes. Click to magnify

<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/Waybar-Layout-Menu.png" /> <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/waybar-all%20sides.png" />   
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Changelogs-Screenshots/waybar-left-panel.png" />
