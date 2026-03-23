# 🛠️ Poor Man Updater - Manual

`Poor Man Updater` is a universal update agent designed for your panel. It natively supports Arch Linux (official repositories and AUR) and Flatpak, but can be configured for any distribution via custom commands.

It intelligently caches update checks to avoid spamming repository servers and provides a seamless graphical way to manage, list, and install updates.

---

## 📦 1. Dependencies

* `pacman-contrib` (for `checkupdates` on Arch systems)
* `jgmenu` (for the interactive right-click menu)
* `yad` (for the graphical update list dialog)
* `dunstify` (recommended for notifications)
* *Optional:* An AUR helper (`yay`, `paru`, `trizen`, etc.). Auto-detected.

---

## 🚩 2. Available Flags

`pmupdater` requires an **Action flag** combined with an **Output flag**. Note that output flags are mutually exclusive.

### Polling Action (For Panel Output)
* `-u` : **Update Check.** This is the primary action flag for the panel. You must combine it with an output flag:
    * `pmupdater -u -i` (Outputs an icon path)
    * `pmupdater -u -t` (Outputs text, e.g., `5`)
    * `pmupdater -u -f` (Outputs a Nerd Font glyph)

### Interactive Actions (For Mouse Clicks)
* `-m` : Open the interactive `jgmenu` (main menu).
* `-n` : Open a `yad` window listing all pending packages.
* `-U` : Launch your terminal and execute the system upgrade.
* `-e` : Clean the package manager cache.
* `-p` : Toggle Flatpak update checking on/off.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display pending updates on your panel, define the output flag. Choose **one** output format (`-i`, `-t`, or `-f`).

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Updater)
execp = pmupdater -u -i
```

**Example for `Waybar`:**
```json
"custom/pmupdater": {
    "exec": "pmupdater -u -f"
}
```

**Example for `sfwbar`:**
```iconconfig
# In sfwbar, define the command before the layout
define UpdateIcon = Exec("pmupdater -u -i")
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to interact with the updates. We recommend `-m` for the menu and `-n` for the package list.

**Example for `tint2`:**
```ini
left_click = pmupdater -m
right_click = pmupdater -n
```

**Example for `Waybar`:**
```json
"on-click": "pmupdater -m",
"on-click-right": "pmupdater -n"
```

**Example for `sfwbar`:**
```iconconfig
action[Click] = "pmupdater -m"
action[RightClick] = "pmupdater -n"
```

---

## 🧩 5. Putting it all together: Complete Integration

Since checking for updates involves network requests, we recommend a large polling interval (e.g., 3600s). `pmupdater` sends a signal to your panel after an upgrade to refresh the counter immediately.

### Complete `tint2` block:
To see the "Checking..." animation, use `execp_continuous = 1`.
```ini
#-------------------------------------
# Executor 1 (Updater)
execp = pmupdater -u -i
execp_interval = 3600
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 1
execp_markup = 1
left_click = pmupdater -m
right_click = pmupdater -n
```

### Complete `Waybar` block:
Uses Signal 8 (`RTMIN+8`) for instant refresh.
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

### Complete `sfwbar` block:
Sfwbar uses milliseconds (3600000ms = 1 hour).
```iconconfig
layout {
  label {
    value = UpdateIcon
    style = "updater_style"
    interval = 3600000
    trigger = "sig8"
    action[Click] = "pmupdater -m"
    action[RightClick] = "pmupdater -n"
  }
}
```

---

## ⚙️ 6. Advanced Configuration

Settings are stored in `~/.config/pmt2e/pmupdater.conf`.

* **enable_flatpak**: Set to `"true"` to include Flatpak updates.
* **waybar_signal**: Default is `8`. Matches `"signal": 8` in Waybar.
* **sfwbar_signal**: Default is `8`. Matches `trigger = "sig8"` in sfwbar.

### Non-Arch Distributions
Override the default commands in the config file:
```ini
# Example for Debian/Ubuntu
check_cmd="apt list --upgradable 2>/dev/null | grep -c /"
upgrade_cmd="x-terminal-emulator -e 'sudo apt update && sudo apt upgrade'"
clean_cmd="sudo apt autoremove && sudo apt clean"
```