# PoorMan Battery Agent - Manual

`pmbattery` is a lightweight battery monitor. It uses standard tools like `acpi` for quick polling, but dives deep into your system's raw sysfs (`/sys/class/power_supply`) to extract advanced hardware metrics like real-time Watt draw, battery health, and cycle count.

It also features built-in critical alarms with customizable audio notifications and thresholds.

---

## 📦 1. Dependencies

To use all the features of `pmbattery`, ensure the following packages are installed on your system:
* `acpi` (used for fast polling of the battery percentage and state)
* `jgmenu` (for the interactive menu)
* `yad` (for the advanced details and configuration GUI)
* `dunstify` (or compatible daemon, for notifications)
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
* `-n` : Trigger a desktop notification. Plays an alarm if below the critical threshold.
* `-d` : Open a `yad` dialog showing advanced details (Watts, Health %, Cycles).
* `-c` : Open the Configuration GUI to set thresholds and alarm sounds.
* `-m` : Open the interactive `jgmenu`.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the battery status on your panel, start by defining the output flag. Choose **one** output format (`-t`, `-f`, or `-i`).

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
```iconconfig
# In sfwbar, define the command before the layout
define BatIcon = Exec("pmbattery -f")
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to view detailed metrics or configure the alarms. We recommend `-m` for the menu, `-n` for a quick notification, and `-d` for advanced hardware details.

**Example for `tint2`:**
```ini
left_click = pmbattery -m
middle_click = pmbattery -n
right_click = pmbattery -d
```

**Example for `Waybar`:**
```json
"on-click": "pmbattery -m",
"on-click-middle": "pmbattery -n",
"on-click-right": "pmbattery -d"
```

**Example for `sfwbar`:**
```iconconfig
action[Click] = "pmbattery -m"
action[MiddleClick] = "pmbattery -n"
action[RightClick] = "pmbattery -d"
```

---

## 🧩 5. Putting it all together: Complete Integration

A polling interval of **30 seconds** is ideal for battery modules to balance accuracy and power consumption.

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
*(⚠️ **Note:** If using `-i`, set `execp_has_icon = 1`).*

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
Sfwbar uses milliseconds (30000ms = 30 seconds).
```iconconfig
layout {
  label {
    value = BatIcon
    style = "battery_style"
    interval = 30000
    action[Click] = "pmbattery -m"
    action[MiddleClick] = "pmbattery -n"
    action[RightClick] = "pmbattery -d"
  }
}
```

---

## ⚙️ 6. Advanced Configuration (Thresholds & Alarms)

`pmbattery` allows you to customize notifications and the critical alarm sound via the configuration GUI:
```bash
pmbattery -c
```

This dialog allows you to set:
1. **Notification Threshold (%):** Level that triggers the "Critical" alarm (default: 5%).
2. **Normal/Critical Notify (ms):** How long notifications stay on screen.
3. **Alarm Sound:** Choose the audio file (`.wav`, `.oga`) to play when critical.

Settings are saved to `~/.config/pmt2e/pmbattery.conf`.