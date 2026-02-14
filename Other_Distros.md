Other Distros:

#### - When copying this dots for other distros, I recommend running the copy.sh, or atleast follow the scripts. There are certain functions needed like symlinks
- See there [`Copy and Update Wiki`](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Install_&_Update)

### 💨 Will this work on NixOS?
- 07 Sept 2024 - Official launch of NixOS Hyprland :) [NixOS-Hyprland](https://github.com/LinuxBeginnings/NixOS-Hyprland)

<details>
<summary align=center>👉🏻 Previous Post about using this dots for NixOS </summary>

- Make sure to install / configure NixOS accordingly. List of the apps required are stated on this wiki [`LINK`](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Packages_Required)
- my NixOS configs [`LINK`](https://github.com/LinuxBeginnings/NixOS-configs)

> [!NOTE]
> My NixOS configs above are with flakes and Grub as bootloader!

- GTK Themes and Icons [`LINK`](https://github.com/LinuxBeginnings/GTK-themes-icons)
- Make sure you have `services.envfs.enable = true` on your configuration.nix else most scripts wont work.
- If you dont like to add that, change all the scripts in `~/.config/hypr/scripts` shebangs to `#!/usr/bin/env bash` from `#!/bin/bash`
- I highly recommend to use unstable channel. Stable channel have old packages
- Polkit setup was abit pain to setup in NixOS. However, a recommended Polkit to install is `polkit_gnome`. Copy.sh will detect if you are running NixOS and will edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` accordingly.

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-ScreenShots/NixOS/NixOS-Jul2024.png" />

</details>

### 🧞 Will this work on Gentoo?
- Yes. I am using same configs on my Gentoo (systemd). Install the packages-required stated on this wiki.
- pamixer from overlays (zugaina), broke the volume increase function. It does not accept limiting volume to 150%. Suggest you install pamixer from [`SOURCE`](https://github.com/cdemoulins/pamixer)

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-ScreenShots/Gentoo/Gentoo.png" />

### ⁉️ Hey how about non-systemd distros like Void and Artix?
- no plans at this moment. But if you install the packages yourself, in theory, KooL's Dots should work