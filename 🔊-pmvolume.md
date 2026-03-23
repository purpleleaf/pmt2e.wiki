# 🔊 PMT2e Volume Agent - Manual

`pmvolume` is a fast, lightweight ALSA volume executor. It provides seamless volume control, mute toggling, and on-screen notifications (`dunst`). 

Beyond basic volume control, it includes an advanced Configuration GUI to set your preferred mixer, and a powerful **Sound Card & Device Selector** that automatically configures your `~/.asoundrc` for speakers, headphones, or HDMI outputs.

---

## 📦 1. Dependencies

To use all the features of `pmvolume`, ensure the following packages are installed on your system:
* `alsa-utils` (provides `amixer` and `aplay`)
* `jgmenu` (for the interactive menu)
* `yad` (for the configuration and selector GUIs)
* `dunstify` (or compatible daemon, for volume popups)

---

## 🚩 2. Available Flags

Because volume requires dynamic adjustments, `pmvolume` has dedicated action flags designed specifically for mouse wheel interaction.

### Output Flags (For Panel Polling)
* `-t` : Outputs plain text (e.g., `50%` or `Muted`). **[DEFAULT]**
* `-f` : Outputs a volume-aware Nerd Font glyph (e.g., 󰕾, 󰖀, 󰝟).
* `-i` : Outputs a standard GTK icon name based on volume level.

### Action Flags (For Mouse Clicks & Scrolling)
* `-u` : Increase volume (default 5%) and show notification.
* `-d` : Decrease volume and show notification.
* `-x` : Toggle mute state.
* `-m` : Open the interactive `jgmenu`.
* `-M` : Open your configured Audio Mixer (GUI or CLI).
* `-S` : Open the **Sound Card & Device Selector**.
* `-c` : Open the Configuration GUI.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the volume on your panel, set up the polling output. Choose **one** output format (`-i`, `-t`, or `-f`).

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
```iconconfig
# In sfwbar, define the command before the layout
define VolIcon = Exec("pmvolume -f")
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

Volume modules shine with mouse wheel mapping. We recommend `-u`/`-d` for scrolling, `-x` for left-click (mute), and `-m` for right-click (menu).

**Example for `tint2`:**
```ini
left_click = pmvolume -x
right_click = pmvolume -m
scroll_up = pmvolume -u
scroll_down = pmvolume -d
```

**Example for `Waybar`:**
```json
"on-click": "pmvolume -x",
"on-click-right": "pmvolume -m",
"on-scroll-up": "pmvolume -u",
"on-scroll-down": "pmvolume -d"
```

**Example for `sfwbar`:**
```iconconfig
action[Click] = "pmvolume -x"
action[RightClick] = "pmvolume -m"
action[ScrollUp] = "pmvolume -u"
action[ScrollDown] = "pmvolume -d"
```

---

## 🧩 5. Putting it all together: Complete Integration

`pmvolume` sends immediate refresh signals (Signal 9 for Waybar, Signal 5 for sfwbar) when you scroll, allowing for a longer interval (2s) without losing responsiveness.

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

### Complete `Waybar` block:
Uses Signal 9 (`RTMIN+9`) for instant updates.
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
Uses Signal 5 (`sig5`) trigger.
```iconconfig
layout {
  label {
    value = VolIcon
    style = "volume_style"
    interval = 2000
    trigger = "sig5"
    action[Click] = "pmvolume -x"
    action[RightClick] = "pmvolume -m"
    action[ScrollUp] = "pmvolume -u"
    action[ScrollDown] = "pmvolume -d"
  }
}
```

---

## ⚙️ 6. Advanced Configuration & Features

### Sound Card & Device Selector (`-S`)
Unlike standard selectors, `pmvolume` detects both **Cards** and **Devices** (e.g., HDMI 1, HDMI 2, Analog). When you select a device:
1. It writes a persistent `~/.asoundrc`.
2. It targets the specific hardware device ID (e.g., `card 0, device 3`).
3. **HDMI Fallback**: If a digital output (HDMI) lacks an ALSA mixer, `pmvolume` enters a "Fixed" state, displaying 100% and silencing errors to maintain a clean UI.

### The Configuration GUI (`-c`)
* **ALSA Channel**: Choose which control to monitor (Master, PCM, etc.).
* **Volume Step**: Set the sensitivity for your scroll wheel.
* **Mixer App**: Link your favorite mixer (e.g., `alsamixer` or `pavucontrol`).

Settings are stored in `~/.config/pmt2e/pmvolume.conf`.