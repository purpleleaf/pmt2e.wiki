# PMT2e Volume Agent

is a fast, lightweight ALSA volume executor. It provides seamless volume control, mute toggling, and on-screen notifications (`dunst`). 

Beyond basic volume control, it includes an advanced Configuration GUI to set your preferred mixer (like `alsamixer` or `pavucontrol`), and a powerful Sound Card Selector that automatically configures your default ALSA device on the fly.

---

## 📦 1. Dependencies

To use all the features of `pmvolume`, ensure the following packages are installed on your system:
* `alsa-utils` (provides `amixer` for core audio controls)
* `jgmenu` (for the interactive menu)
* `yad` (for the configuration and sound card selector GUIs)
* `dunstify` (or compatible daemon, for volume level popups)

---

## 🚩 2. Available Flags

Because volume requires dynamic adjustments, `pmvolume` has dedicated action flags designed specifically to be mapped to your mouse's scroll wheel.

### Output Flags (For Panel Polling)
* `-t` : Outputs plain text (e.g., `50%` or `Muted`). **[DEFAULT]**
* `-f` : Outputs a volume-aware Nerd Font glyph (e.g., 󰕾, 󰖀, 󰝟).
* `-i` : Outputs a standard GTK icon name based on volume level.

### Action Flags (For Mouse Clicks & Scrolling)
* `-u` : Increase volume by the configured step (default 5%) and show a notification.
* `-d` : Decrease volume by the configured step and show a notification.
* `-x` : Toggle mute state.
* `-m` : Open the interactive `jgmenu` to access the mixer, card selector, and settings.
* `-M` : Open your configured Audio Mixer (GUI or CLI).
* `-S` : Open the Sound Card Selector to change your default audio device.
* `-c` : Open the Configuration GUI.

---

## 🖥️ 3. The Output System (Displaying Data)

Start by setting up the polling output to display your current volume.

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Volume)
execp = pmvolume -i
```

**Example for `Waybar`:**
```json
"custom/pmvolume": {
    "exec": "pmvolume -f"
}
```

**Example for `sfwbar`:**
```ini
module("pmvolume") {
    Command = "pmvolume -i"
}
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

Volume modules shine when you map actions to the scroll wheel. We will bind the scroll wheel to volume Up (`-u`) and Down (`-d`), left click to toggle mute (`-x`), and right click to open the central menu (`-m`).

**Example for `tint2`:** Add the interaction commands to your block:
```ini
#-------------------------------------
# Executor 1 (Volume)
execp = pmvolume -i
left_click = pmvolume -x
right_click = pmvolume -m
scroll_up = pmvolume -u
scroll_down = pmvolume -d
```

**Example for `Waybar`:**
```json
"custom/pmvolume": {
    "exec": "pmvolume -f",
    "on-click": "pmvolume -x",
    "on-click-right": "pmvolume -m",
    "on-scroll-up": "pmvolume -u",
    "on-scroll-down": "pmvolume -d"
}
```

**Example for `sfwbar`:**
```ini
module("pmvolume") {
    Command = "pmvolume -i"
    Action[LeftClick] = "pmvolume -x"
    Action[RightClick] = "pmvolume -m"
    Action[ScrollUp] = "pmvolume -u"
    Action[ScrollDown] = "pmvolume -d"
}
```

---

## 🧩 5. Putting it all together: Complete Integration

Because `pmvolume` automatically sends immediate refresh signals when you use its built-in controls (`-u`, `-d`, `-x`), you can set a slightly longer interval (like 2 seconds) to save resources. The panel will still update instantly when you scroll!

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Volume)
execp = pmvolume -i
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmvolume -x
right_click = pmvolume -m
scroll_up = pmvolume -u
scroll_down = pmvolume -d
```
*(⚠️ **Remember:** If you use the `-t` or `-f` flag instead of `-i`, you must set `execp_has_icon = 0` and remove `execp_cache_icon`).*

### Complete `Waybar` block:
Notice the `"signal": 9` line. `pmvolume` specifically broadcasts signal 9 to Waybar whenever the volume changes, guaranteeing instant UI updates.
```json
"custom/pmvolume": {
    "exec": "pmvolume -f",
    "interval": 2,
    "on-click": "pmvolume -x",
    "on-click-right": "pmvolume -m",
    "on-scroll-up": "pmvolume -u",
    "on-scroll-down": "pmvolume -d",
    "signal": 9,
    "tooltip": false
}
```

### Complete `sfwbar` block:
```ini
module("pmvolume") {
    Command = "pmvolume -i"
    Interval = 2000
    Action[LeftClick] = "pmvolume -x"
    Action[RightClick] = "pmvolume -m"
    Action[ScrollUp] = "pmvolume -u"
    Action[ScrollDown] = "pmvolume -d"
}
```

---

## ⚙️ 6. Advanced Configuration & Features

`pmvolume` includes built-in tools to manage your audio backend without touching the terminal. 

### The Interactive Menu (`-m`)
When you trigger `pmvolume -m` (e.g., via right-click on your panel), it launches a fast `jgmenu` that acts as a central hub. From this popup menu, you can instantly launch:
1. The **Sound Card Selector**
2. Your configured **Audio Mixer**
3. The **Settings GUI**

### The Configuration GUI (`-c`)
Run `pmvolume -c` to open the settings. Here you can:
* Select the correct **ALSA Channel** (e.g., Master, PCM, Speaker).
* Set the **Volume Step** percentage for your scroll wheel.
* Choose your preferred **Mixer App** (like `alsamixer` or `pavucontrol`) and define whether it's a CLI or GUI application.

### The Sound Card Selector (`-S`)
If you frequently switch between laptop speakers, HDMI output, or USB headphones, run `pmvolume -S` (or click "Card Selector" in the menu).
This opens a `yad` dialog listing all available hardware sound cards detected by the kernel. Select one, and `pmvolume` will instantly write a new `~/.asoundrc` file to route all default ALSA audio through that specific device!