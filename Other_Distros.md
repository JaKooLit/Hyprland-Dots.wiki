Other Distros:

#### - When copying this dots for other distros, I recommend running the copy.sh, or atleast follow the scripts. There are certain functions needed like symlinks
- See there [`Copy and Update Wiki`](https://github.com/JaKooLit/Hyprland-Dots/wiki/Install_&_Update)

### 💨 Will this work on NixOS?
- I highly recommend to use unstable channel. Stable channel have old packages
- my NixOS configs [`LINK`](https://github.com/JaKooLit/NixOS-configs)
- Yes. Make sure you have `services.envfs.enable = true` on your configuration.nix else most scripts wont work.
- If you dont like to add that, change all the scripts in `~/.config/hypr/scripts` shebangs to `#!/usr/bin/env bash` from `#!/bin/bash`
- Polkit setup was abit pain to setup in NixOS. If you use this dots, you can add in your configuration.nix and then edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` . On the bottom part, uncomment `exec-once = $scriptsDir/Polkit-NixOS.sh` to have Polkit on startup
> May 2024 NixOS status
- Found out that I need to this `services.xserver.enable = true;` for AGS overview to work properly. Very weird. NOTE: once this is enabled, gdm will also be enabled. So you need to disable it. Browse my NixOS Configs

<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-ScreenShots/NixOS/NixOS.png" />

### 💨 Will this work on Gentoo?
- Yes. I am using same configs on my Gentoo (systemd). Install the packages-required stated on this wiki.
- pamixer from overlays (zugaina), broke the volume increase function. It does not accept limiting volume to 150%. Suggest you install pamixer from source
<img align="center" width="100%" src="https://raw.githubusercontent.com/JaKooLit/screenshots/main/Hyprland-ScreenShots/Gentoo/Gentoo.png" />