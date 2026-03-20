# 🔄 pmupdater (Poor Man Updater)

`pmupdater` is a universal update agent designed for your panel. It natively supports Arch Linux (official repositories and AUR) and Flatpak, but can be easily configured to work with any other distribution (like Debian/Ubuntu or Fedora) via custom commands.

It intelligently caches update checks to avoid spamming repository servers and provides a seamless graphical way to manage, list, and install updates.

---

## 📦 1. Dependencies

To use all the features of `pmupdater`, ensure the following packages are installed on your system:
* `pacman-contrib` (provides the `checkupdates` binary for Arch systems)
* `jgmenu` (for the interactive right-click menu)
* `yad` (for the graphical update list dialog)
* `dunstify` (or a similar notification daemon)
* *Optional:* An AUR helper (`yay`, `paru`, `trizen`, or `aura`). The script will auto-detect it.

---

## 🚩 2. Available Flags

Unlike other scripts where the output flag alone is enough for polling, `pmupdater` requires an **Action flag** even for checking updates. 

### Polling Action (For Panel Output)
* `-u` : **Update Check.** This is the primary action flag for the panel. You must combine it with an output flag:
    * `pmupdater -u -i` (Outputs an icon path)
    * `pmupdater -u -t` (Outputs text, e.g., `Upd: 5`)
    * `pmupdater -u -f` (Outputs a Nerd Font glyph)

### Interactive Actions (For Mouse Clicks)
* `-m` : Open the interactive `jgmenu` (allows you to trigger all other actions).
* `-n` : Open a `yad` window listing all pending packages.
* `-U` : Launch your terminal and automatically execute the system upgrade.
* `-e` : Clean the package manager cache.
* `-p` : Toggle Flatpak update checking on/off.
* `-h` : Show the help message in the terminal.

---

## 🛠️ 3. Panel Integration Examples

Since checking for updates involves network requests to external servers, **it is highly recommended to set a large polling interval, such as 3600 seconds (1 hour) or more**. The script already handles its own internal cooldown cache to prevent server spam, but a high interval ensures your system resources remain completely free.

### Integration in `tint2`
Copy this complete block into your `tint2rc`. It uses the `-u -i` flags for polling the icon, and `-m` / `-n` for mouse interactions.

```ini
#-------------------------------------
# Executor 1 (Updater)
execp = pmupdater -u -i
execp_interval = 3600
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmupdater -m
right_click = pmupdater -n
```
*(⚠️ **Remember:** If you use `-u -t` or `-u -f` instead of `-i`, you must set `execp_has_icon = 0` and remove `execp_cache_icon`).*

### Integration in `Waybar`
Add this custom module to your config. Waybar updates can also be triggered immediately by the script via signal (`"signal": 8`) after you perform an upgrade or clean the cache.

```json
"custom/pmupdater": {
    "exec": "pmupdater -u -f",
    "interval": 3600,
    "on-click": "pmupdater -m",
    "on-click-right": "pmupdater -n",
    "signal": 8,
    "tooltip": false
}
```

### Integration in `sfwbar`
Add the following module to your sfwbar configuration file. Note that sfwbar uses milliseconds for its interval (3600000 ms = 1 hour).

```ini
module("pmupdater") {
    Command = "pmupdater -u -i"
    Interval = 3600000
    Action[LeftClick] = "pmupdater -m"
    Action[RightClick] = "pmupdater -n"
}
```

---

## ⚙️ 4. Advanced Configuration (Non-Arch Distros & Flatpak)

On its first run, the script creates a configuration file located at `~/.config/pmt2e/pmupadater.conf`.
You don't need to touch it if you use Arch Linux with a standard setup, but you can edit it to override the default behavior:

* **Enable Flatpak:** Set `enable_flatpak="true"` to include Flatpak packages in the update count.
* **Force AUR Helper:** Set `arch_use_helper="true"` to forcefully include AUR packages.
* **Custom Terminal:** The script auto-detects your terminal, but you can force one (e.g., `terminal="kitty"`).

**Using `pmupdater` on Debian/Ubuntu/Fedora:**
You can bypass the Arch Linux defaults by setting custom commands in the config file:
```ini
# Example for Debian/Ubuntu
check_cmd="apt list --upgradable 2>/dev/null | grep -c /"
upgrade_cmd="sudo apt update && sudo apt upgrade"
clean_cmd="sudo apt autoremove && sudo apt clean"
```