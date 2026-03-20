# PMT2e Battery Agent

is a lightweight battery monitor. It uses standard tools like `acpi` for quick polling, but dives deep into your system's raw sysfs (`/sys/class/power_supply`) to extract advanced hardware metrics like real-time Watt draw, battery health, and cycle count.

It also features built-in critical alarms with customizable audio notifications and thresholds.

---

## 📦 1. Dependencies

To use all the features of `pmbattery`, ensure the following packages are installed on your system:
* `acpi` (used for fast polling of the battery percentage and state)
* `jgmenu` (for the interactive menu)
* `yad` (for the advanced details and configuration GUI)
* `dunstify` (or compatible daemon, for battery level notifications)
* `alsa-utils` (provides `aplay` to play the critical alarm sound)

---

## 🚩 2. Available Flags

Remember the core rule: use Output flags for the panel polling, and Action flags for your mouse clicks.

### Output Flags (For Panel Polling)
* `-t` : Outputs plain text (e.g., `50%`). **[DEFAULT]**
* `-T` : Outputs text extended with time remaining (e.g., `50% (01:20:00)`).
* `-f` : Outputs a percentage-aware Nerd Font glyph (e.g., 󰁹, 󰂄).
* `-i` : Outputs a standard GTK icon name based on battery level.

### Action Flags (For Mouse Clicks)
* `-n` : Trigger a desktop notification with current level and status. If the battery is below the critical threshold, it plays an alarm sound.
* `-d` : Open a `yad` dialog showing advanced hardware details (Draw in Watts, Health/Capacity %, Cycle Count).
* `-c` : Open the Configuration GUI to set thresholds and alarm sounds.
* `-m` : Open the interactive `jgmenu` to access details and settings.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the battery status on your panel, start by defining the output flag.

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Battery)
execp = pmbattery -t
```

**Example for `Waybar`:**
```json
"custom/pmbattery": {
    "exec": "pmbattery -f"
}
```

**Example for `sfwbar`:**
```ini
module("pmbattery") {
    Command = "pmbattery -i"
}
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to view detailed metrics or configure the alarms. We recommend `-m` for a quick menu, `-n` for a fast notification, and `-d` for the advanced hardware details.

**Example for `tint2`:** Add the click commands to your block:
```ini
#-------------------------------------
# Executor 1 (Battery)
execp = pmbattery -t
left_click = pmbattery -m
middle_click = pmbattery -n
right_click = pmbattery -d
```

**Example for `Waybar`:**
```json
"custom/pmbattery": {
    "exec": "pmbattery -f",
    "on-click": "pmbattery -m",
    "on-click-middle": "pmbattery -n",
    "on-click-right": "pmbattery -d"
}
```

**Example for `sfwbar`:**
```ini
module("pmbattery") {
    Command = "pmbattery -i"
    Action[LeftClick] = "pmbattery -m"
    Action[MiddleClick] = "pmbattery -n"
    Action[RightClick] = "pmbattery -d"
}
```

---

## 🧩 5. Putting it all together: Complete Integration

A polling interval of **30 seconds** is ideal for battery modules. It updates frequently enough to give you an accurate reading, but is light enough to not drain the battery it's trying to monitor.

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Battery)
execp = pmbattery -t
execp_interval = 30
execp_has_icon = 0
execp_continuous = 0
execp_markup = 1
left_click = pmbattery -m
middle_click = pmbattery -n
right_click = pmbattery -d
```
*(⚠️ **Remember:** If you use the `-i` flag instead of `-t` or `-f`, you must set `execp_has_icon = 1` and add `execp_cache_icon = 1`).*

### Complete `Waybar` block:
```json
"custom/pmbattery": {
    "exec": "pmbattery -f",
    "interval": 30,
    "on-click": "pmbattery -m",
    "on-click-middle": "pmbattery -n",
    "on-click-right": "pmbattery -d",
    "tooltip": false
}
```

### Complete `sfwbar` block:
Note that sfwbar uses milliseconds for its interval (30000 ms = 30 seconds).
```ini
module("pmbattery") {
    Command = "pmbattery -i"
    Interval = 30000
    Action[LeftClick] = "pmbattery -m"
    Action[MiddleClick] = "pmbattery -n"
    Action[RightClick] = "pmbattery -d"
}
```

---

## ⚙️ 6. Advanced Configuration (Thresholds & Alarms)

`pmbattery` allows you to customize the behavior of battery notifications and the critical alarm sound. 

You can configure these settings by running:
```bash
pmbattery -c
```

This will open a graphical interface where you can set:
* **Notification Threshold (%):** The battery level that triggers the "Critical" alarm (default is 5%).
* **Normal Notify (ms):** How long standard battery notifications stay on screen.
* **Critical Notify (ms):** How long low battery warnings stay on screen.
* **Alarm Sound:** Choose the `.wav` or `.oga` audio file that will play when the critical threshold is reached.

Settings are saved automatically to `~/.config/pmt2e/pmbattery.conf`.