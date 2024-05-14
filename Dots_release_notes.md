Created this for easy reference rather than clicking each releases

## v2.2.11
So after a week of poking around new things, I now present to you v2.2.11 :)

## Breaking Changes
- Have now move to wallust. You need v3 of wallust. V2.10 and older wont work. For Arch users, you can just install wallust-git from AUR. Other Distro, compile and install the wallust dev branch
- Im setting a new GTK Themes and Icons. [`LINK`](https://github.com/JaKooLit/GTK-themes-icons). Not really a breaking changes but the automatic install copy for this dots, it was set to initially boot with these new GTK themes and icons. You dont have to install it. After boot, you will just have to reset your GTK themes and icons using nwg-look or anything you prefer. Or you can switch to Dark / Light theme and it should apply your previous GTK themes

Naturally, I have adjusted all the Distro-Hyprland scripts (Arch, Debian, Fedora, OpenSuse and Ubuntu 24.04).

 That is why I highly suggest you to re-download and re-install these Hyprland install scripts irrespective of which Hyprland Dots version you are currently using.

- If you are coming from Hyprland-Dots v2.2.10 , you can just install ags, wallust and new GTK Themes and Icons and just ran the copy.sh, release.sh or even the upgrade.sh . (Choose only one... Duh) Please see the wiki I have created [`HERE`](https://github.com/JaKooLit/Hyprland-Dots/wiki/Install_&_Update) about copy, release and upgrade.sh's

## Some new Features for this dots
### AGS Overview 
- Huge thanks to @SherLock707 for this . Special thanks to @JohnRTitor for his test and contributions on this

### For multi-monitor users, Im happy to announce that you can set any wallpapers individually :) All the wallpaper scripts, even the random ones are now only on active monitors o
 :)

### Dare I say I forgot wallust? :)
- Because pywal and neofetch are now in public Archive, need to find alternative. I know there is pywal16-colors but he need to update his readme as well... But, I see greatness ahead of color tweaking with wallust. I just hope maintainer of wallust need to double time to release and pack to major distros. :) 

## Distro-Hyprland install scripts
Normally I dont state here but I believe that since this is like the center of attraction for those scripts, better to mention here. Dont you guys agree? 😉

### Arch Linux
- Well not really much issue here. Its just flexible and bleeding edge
- reminder aylur-gtk-shell and wallust-git to install 

### Fedora Linux
- Well only issue is NO workspace on waybar. This is because fedora need to update their waybar repo. Some huge changes on Hyprland  socket/ipc . Either you will compile waybar from source or wait until they will update. Should be within this week (hopefully)
- Wallust is not on repo, so you have to install from `dev` branch. 
- Owners of Fedora 38 & 39, kindly read the Fedora-Hyprland readme as some manual adjustment on nwg-look else wont install

### OpenSuse TW Linux
- Oh my love and hate with this Distro. Slow package manager plus why the heck sometimes it wants to install sway?!?!? Is there anyway to  "block" this? 
- ags and wallust (dev) need to install from source. 

### Debian 13 Trixie
- I think bleeding edge package and Debian does not really play smooth. Need to baby sit the install scripts
- Same as Fedora Linux, waybar on Debian is slow. But as of this moment, its on SID channel. So soon will be on Trixie I believe :)
- I have set to install Hyprland v0.40 and Waybar will be compiled from source. 
- Well lots of these packages are installed from source anyway 😅

### Ubuntu 24.04 LTS
- Last but not the least, Ubuntu Noble Numbat
- NOTE that Hyprland version that was set to install will be v0.39.1. 
- Why is that? Well being an LTS, I dont expect the wayland-protocols to be updated sooner... and v0.40 needs an up to date dependencies
- But, I have set to install AGS and Wallust so yeah it is still compatible for this Hyprland-Dots release :)

### Gentoo Linux
- Well, you will have to manage it yourself 🤣 . But my Desktop is flawless with these dots :)

### Nixos 
- Well, same as OpenSuse TW, I have a love and hate feelings with this Distro. Thats why it has never been my main distro
- For example, you cant just install from source, plenty things to do to get wallust-dev
- BUT, special thanks to @JohnRTitor since he is pushing for this to wallust developer :) 

### Overall recommendation is to re-download and re-install from Distro-Hyprland script
- Sometimes git pull is NOT enough. I dont know why but I experience it from time to time. That is why I always recommend to Re-download from your Distro-Hyprland install script and reinstall it.
- Please do yourself a favor to go through changelogs and readme! 
- Two benefits for re-downloading the installs scripts. One is that you will get always the latest Hyprland-Dots release. Second, will be helping me to fix some bugs if present 😉. Dont worry I tested them all on my Machines

Some preview of these changelogs are [`HERE`](https://github.com/JaKooLit/Hyprland-Dots/wiki/Changelogs)

Here are some of the changelogs:
- small tweak on WindowRules.conf
- fixed hyprlock delay due to weather. thanks to @SherLock707
- couple of typo and bug fixes
- Wlogout.sh tweaked for higher resolutions (4K) & 1080p
- some waybar style and module tweaks and re-organized
- added new waybar style Wallust - Transparent background
- added new waybar style - Dark Latte-Wallust combined. thanks to mannatsingh from my discord server for the design
- updated rofisearch script to close rofi when toggled
- Rofi configs tweaking to accomodate lower resolutions
- Rofi Beats can play local music. thanks to @Linxford. Need to tweak though as it wont continously play to next music file
- disabled silent moving of thunar to workspace 3. But can still enable in `~/.config/hypr/UserConfigs/WindowRules.conf`
- moving to wallust from pywal. NOTE you need v3 of wallust or the dev branch. wallust stable V2.10 wont work
- Wallpaper Scripts updated (random, select and automatic change) will only set wallpaper on FOCUSED monitor only. NOTE: you need awk for it to work
- ags overview powered by aylur's gtk shell. Huge thanks to @SherLock707


### known issue: New rofi-beats can play local music, however, I cant make it play randomly and continously all the music inside a certain directory and sub-directories

And of course, many thanks to few people who have tested this version, reported some bugs, and help me iron-out these dotfiles.

### Closing remarks 
- As these project requires lots of time to test for compatibilities and such accross distros, perhaps a Kofi or Coffee would be good :)
