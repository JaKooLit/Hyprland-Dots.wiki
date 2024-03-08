This will be use for NixOS related part

#### 💨 Will this work on NixOS?
- Yes. Make sure you have `services.envfs.enable = true` on your configuration.nix else most scripts wont work.
- If you dont like to add that, change all the scripts in `~/.config/hypr/scripts` shebangs to `#!/usr/bin/env bash` from `#!/bin/bash`

#### 💨 Will this work on Gentoo?
- Yes. I am using same configs on my Gentoo (systemd). Install the packages-required stated on this wiki.