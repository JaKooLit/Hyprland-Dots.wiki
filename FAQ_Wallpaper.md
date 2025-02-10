## 🎗️ Wallpaper related FAQ

#### ♨️ How to add your own wallpaper
- Just add your wallpaper in ~/Pictures/wallpapers and choose it with SUPER W.

- Dark & Light wallpapers are placed in `~/Pictures/wallpapers/Dynamic-Wallpapers/`

#### 💻 Changing hyprlock default background
- By default, hyprlock background will NOT follow current wallpaper.
- To change hyprlock background, set a preferred wallpaper using `SUPER W`.
- Once wallpaper changed, do `SUPER SHIFT W`. 
  - Choose desired wallpaper effects. 
  - Select "No effect" to set the hyprlock background to match the current wallpaper. 

- To set another wallpaper, edit `~/.config/hypr/hyprlock.conf` . Look for path under background. Edit as desired. [`LINK for Configuring Hyprlock`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/)
- if you want to change the hyprlock background to follow current wallpaper, edit `~/.config/hypr/hyprlock.conf` change the line `path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_modified` to `path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_current` (this line will be added to v2.3.3)

#### ♨️ Automatic wallpaper change 
- Disabled by default from v2.2.13-1. You can re-enable it by editing it as shown below.
- By default, it is changing wallpaper every 30 mins. If you don't want that, you can edit `~.config/hypr/UserConfigs/Startup_Apps.conf`  with your favorite text editor or SUPER E , choose view Execs.conf . comment by adding # on exec-once = $SwwwRandom $WallpaperPath # random wallpaper switcher every 30 minutes. Reboot to take effect as logout does not work since the initial part of script (timer) is already loaded in system's memory
- From Hyprland-Dots v2.2, the Automatic wallpaper script will not refresh waybar anymore. Means the wallust colors on waybars wont take effect. To quickly apply the wallust colors on waybar, you can press `SUPER ALT R` to refresh it.