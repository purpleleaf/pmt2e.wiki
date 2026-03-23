# ☀️ PMT2e Brightness Agent - Manual

`pmbrightness` is a lightweight, responsive script to monitor and adjust your screen's backlight. It dynamically detects your system's backlight utility (`light`, `brightnessctl`, or `xbacklight`) and routes commands to the right backend.

It fully supports mouse wheel scrolling for incremental adjustments, smooth on-screen `dunst` notifications, and a quick popup menu for setting specific brightness levels.

---

## 📦 1. Dependencies

To use `pmbrightness`, ensure you have **one** of the following backlight utilities installed:
* `light`
* `brightnessctl`
* `xbacklight`

**Universal Requirements:**
* `jgmenu` (for the interactive menu)
* `yad` (for error dialogs)
* `dunstify` (or compatible daemon, for the brightness level overlay)
* *(Optional)* `pmgui-scale` (for the external GUI slider, triggered with `-g`)

---

## 🚩 2. Available Flags

`pmbrightness` uses Output flags for panel polling and Action flags for mouse interactions.

### Output Flags (For Panel Polling)
* `-t` : Outputs plain text (e.g., `Bri: 75%`). **[DEFAULT]**
* `-f` : Outputs a brightness-aware Nerd Font glyph (e.g., 󰃠, 󰃟, 󰃞).
* `-i` : Outputs the absolute path to a brightness SVG icon.

### Action Flags (For Mouse Clicks & Scrolling)
* `-u` : Increase brightness by 5% and show a notification.
* `-d` : Decrease brightness by 5% and show a notification.
* `-s NUM` : Set brightness to a specific percentage (e.g., `-s 50`).
* `-m` : Open the interactive `jgmenu` to select preset levels.
* `-g` : Launch the external `pmgui-scale` GUI slider (if installed).
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the brightness level on your panel, set up the polling output. Choose **one** output format (`-i`, `-t`, or `-f`).

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Brightness)
execp = pmbrightness -i
```

**Example for `Waybar`:**
```json
"custom/pmbrightness": {
    "exec": "pmbrightness -f"
}
```

**Example for `sfwbar`:**
```iconconfig
# In sfwbar, define the command before the layout
define BriIcon = Exec("pmbrightness -f")
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

Brightness is best controlled with the scroll wheel. Bind `-u` (Up) and `-d` (Down) to scrolling, and use a click to open the presets menu (`-m`).

**Example for `tint2`:**
```ini
left_click = pmbrightness -m
scroll_up = pmbrightness -u
scroll_down = pmbrightness -d
```

**Example for `Waybar`:**
```json
"on-click": "pmbrightness -m",
"on-scroll-up": "pmbrightness -u",
"on-scroll-down": "pmbrightness -d"
```

**Example for `sfwbar`:**
```iconconfig
action[LeftClick] = "pmbrightness -m"
action[ScrollUp] = "pmbrightness -u"
action[ScrollDown] = "pmbrightness -d"
```

---

## 🧩 5. Putting it all together: Complete Integration

A polling interval of **2 seconds** provides a good balance between responsiveness and resource usage.

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Brightness)
execp = pmbrightness -i
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmbrightness -m
scroll_up = pmbrightness -u
scroll_down = pmbrightness -d
```
*(⚠️ **Note:** If using `-t` or `-f`, set `execp_has_icon = 0`).*

### Complete `Waybar` block:
```json
"custom/pmbrightness": {
    "exec": "pmbrightness -f",
    "interval": 2,
    "on-click": "pmbrightness -m",
    "on-scroll-up": "pmbrightness -u",
    "on-scroll-down": "pmbrightness -d",
    "tooltip": false
}
```

### Complete `sfwbar` block:
Sfwbar uses milliseconds (2000ms = 2 seconds).
```iconconfig
layout {
  label {
    value = BriIcon
    style = "brightness_style"
    interval = 2000
    action[LeftClick] = "pmbrightness -m"
    action[ScrollUp] = "pmbrightness -u"
    action[ScrollDown] = "pmbrightness -d"
  }
}
```

---

## ⚙️ 6. Advanced Controls: The Preset Menu

Clicking the brightness icon (mapped to `pmbrightness -m`) opens a quick `jgmenu` allowing you to instantly set common presets:
* **Max (100%)**
* **High (75%)**
* **Medium (50%)**
* **Low (25%)**
* **Night (5%)**

This menu also provides a shortcut to launch the `pmgui-scale` visual slider if the utility is detected on your system.