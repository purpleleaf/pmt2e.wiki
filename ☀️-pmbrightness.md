# PMT2e Brightness Agent

is a lightweight, responsive script to monitor and adjust your screen's backlight. It dynamically detects your system's backlight utility (`light`, `brightnessctl`, or `xbacklight`) and routes commands to the right backend.

It fully supports mouse wheel scrolling for incremental adjustments, smooth on-screen `dunst` notifications, and a quick popup menu for setting specific brightness levels.

---

## 📦 1. Dependencies

To use `pmbrightness`, make sure you have **one** of the following backlight utilities installed:
* `light`
* `brightnessctl`
* `xbacklight`

**Universal Requirements:**
* `jgmenu` (for the interactive menu)
* `yad` (for error dialogs)
* `dunstify` (or compatible daemon, for the brightness level overlay)
* *(Optional)* `pmgui-scale` (if you want an external GUI slider, triggered with `-g`)

---

## 🚩 2. Available Flags

Similar to `pmvolume`, `pmbrightness` uses Output flags to display the current level on the panel and Action flags to change the level using mouse interactions.

### Output Flags (For Panel Polling)
* `-t` : Outputs plain text (e.g., `Bri: 75%`). **[DEFAULT]**
* `-f` : Outputs a brightness-aware Nerd Font glyph (e.g., 󰃠, 󰃟, 󰃞).
* `-i` : Outputs the absolute path to a brightness SVG icon.

### Action Flags (For Mouse Clicks & Scrolling)
* `-u` : Increase brightness by 5% and show a notification.
* `-d` : Decrease brightness by 5% and show a notification.
* `-s NUM` : Set brightness to a specific percentage (e.g., `-s 50`).
* `-m` : Open the interactive `jgmenu` to select preset brightness levels.
* `-g` : Launch the external `pmgui-scale` GUI slider (if installed).
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

Set up the polling output on your panel to continuously monitor the current brightness level.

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
```ini
module("pmbrightness") {
    Command = "pmbrightness -i"
}
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

Just like audio, brightness is best controlled with your mouse scroll wheel. Bind the scroll actions to `-u` (Up) and `-d` (Down), and use a mouse click to open the quick presets menu (`-m`).

**Example for `tint2`:** Add the click and scroll commands:
```ini
#-------------------------------------
# Executor 1 (Brightness)
execp = pmbrightness -i
left_click = pmbrightness -m
scroll_up = pmbrightness -u
scroll_down = pmbrightness -d
```

**Example for `Waybar`:**
```json
"custom/pmbrightness": {
    "exec": "pmbrightness -f",
    "on-click": "pmbrightness -m",
    "on-scroll-up": "pmbrightness -u",
    "on-scroll-down": "pmbrightness -d"
}
```

**Example for `sfwbar`:**
```ini
module("pmbrightness") {
    Command = "pmbrightness -i"
    Action[LeftClick] = "pmbrightness -m"
    Action[ScrollUp] = "pmbrightness -u"
    Action[ScrollDown] = "pmbrightness -d"
}
```

---

## 🧩 5. Putting it all together: Complete Integration

A polling interval of **2 seconds** provides a good balance, ensuring the panel reflects any changes made via keyboard shortcuts or external tools without using unnecessary resources.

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
*(⚠️ **Remember:** If using `-t` or `-f` instead of `-i`, you must set `execp_has_icon = 0` and remove `execp_cache_icon`).*

### Complete `Waybar` block:
*(Note: You might need to configure a custom signal in your Waybar config if you want instant refreshes similar to volume, though a 2-second interval is usually fast enough).*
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
```ini
module("pmbrightness") {
    Command = "pmbrightness -i"
    Interval = 2000
    Action[LeftClick] = "pmbrightness -m"
    Action[ScrollUp] = "pmbrightness -u"
    Action[ScrollDown] = "pmbrightness -d"
}
```

---

## ⚙️ 6. Advanced Controls: The Preset Menu

If you don't want to scroll repeatedly, just use the built-in menu! 

Clicking the brightness icon (mapped to `pmbrightness -m`) opens a quick `jgmenu` allowing you to instantly set your screen to common presets:
* **Max (100%)**
* **High (75%)**
* **Medium (50%)**
* **Low (25%)**
* **Night (5%)**

This menu also provides a shortcut to open the `pmgui-scale` visual slider, if you have that utility installed.