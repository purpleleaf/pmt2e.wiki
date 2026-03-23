# PoorMan Workspace Agent - Manual

`pmdesktop` is a workspace manager designed to switch and manage virtual desktops. While it works with any window manager via `wmctrl`, it features special deep integration for **Openbox**, allowing you to change the total number of available desktops persistently by modifying your `rc.xml` configuration on the fly.

---

## 📦 1. Dependencies

To use all the features of `pmdesktop`, ensure the following packages are installed:
* **wmctrl** (Essential for interacting with the Window Manager)
* **jgmenu** (For the interactive workspace switcher menu)
* **yad** (For the "Desktop Settings" GUI)

---

## 🚩 2. Available Flags

`pmdesktop` allows you to navigate workspaces using the mouse wheel or select them directly via an interactive menu.

### Output Flags (For Panel Polling)
* **`-t`**: Outputs plain text (e.g., `1/4`). **[DEFAULT]**
* **`-f`**: Outputs a Nerd Font glyph with the workspace number (e.g., 󰇄 1).
* **`-i`**: Outputs the absolute path to a workspace SVG icon.

### Action Flags (For Mouse Clicks & Scrolling)
* **`-u`**: Switch to the next workspace (Up).
* **`-d`**: Switch to the previous workspace (Down).
* **`-s NUM`**: Switch to a specific workspace index (starts from 0).
* **`-m`**: Open the interactive `jgmenu` switcher.
* **`-G`**: Launch the GUI to set the total number of desktops (Openbox specific).
* **`-h`**: Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the current workspace on your panel, set up the polling output. Choose **one** output format (`-i`, `-t`, or `-f`).

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Workspace)
execp = pmdesktop -t
```

**Example for `Waybar`:**
```json
"custom/pmdesktop": {
    "exec": "pmdesktop -f"
}
```

**Example for `sfwbar`:**
```iconconfig
# In sfwbar, define the command before the layout
define DesktopIcon = Exec("pmdesktop -f")
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

The best way to use `pmdesktop` is mapping the mouse wheel for fast switching and the middle click for the visual menu.

**Example for `tint2`:**
```ini
middle_click = pmdesktop -m
right_click = pmdesktop -G
scroll_up = pmdesktop -u
scroll_down = pmdesktop -d
```

**Example for `Waybar`:**
```json
"on-click-middle": "pmdesktop -m",
"on-click-right": "pmdesktop -G",
"on-scroll-up": "pmdesktop -u",
"on-scroll-down": "pmdesktop -d"
```

**Example for `sfwbar`:**
```iconconfig
action[MiddleClick] = "pmdesktop -m"
action[RightClick] = "pmdesktop -G"
action[ScrollUp] = "pmdesktop -u"
action[ScrollDown] = "pmdesktop -d"
```

---

## 🧩 5. Putting it all together: Complete Integration

Because workspace switching is a core UI interaction, we recommend a fast polling interval of **1 second**.

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Workspace)
execp = pmdesktop -t
execp_interval = 1
execp_has_icon = 0
execp_continuous = 0
execp_markup = 1
middle_click = pmdesktop -m
right_click = pmdesktop -G
scroll_up = pmdesktop -u
scroll_down = pmdesktop -d
```

### Complete `Waybar` block:
```json
"custom/pmdesktop": {
    "exec": "pmdesktop -f",
    "interval": 1,
    "on-click-middle": "pmdesktop -m",
    "on-click-right": "pmdesktop -G",
    "on-scroll-up": "pmdesktop -u",
    "on-scroll-down": "pmdesktop -d",
    "tooltip": false
}
```

### Complete `sfwbar` block:
Sfwbar uses milliseconds (1000ms = 1 second).
```iconconfig
layout {
  label {
    value = DesktopIcon
    style = "desktop_style"
    interval = 1000
    action[MiddleClick] = "pmdesktop -m"
    action[RightClick] = "pmdesktop -G"
    action[ScrollUp] = "pmdesktop -u"
    action[ScrollDown] = "pmdesktop -d"
  }
}
```

---

## ⚙️ 6. Advanced Management: The Workspace Menu

`pmdesktop` features two powerful management tools:

### The Switcher Menu (`-m`)
Triggering `pmdesktop -m` opens a dynamic `jgmenu` that detects your active desktops. It marks the current workspace with a "●" and others with "○", allowing for instant navigation.

### Desktop Settings GUI (`-G`)
Specifically for **Openbox**, `pmdesktop -G` launches a `yad` form to change the total number of desktops (up to 10). 

* It modifies your `~/.config/openbox/rc.xml` persistently.
* It triggers `openbox --reconfigure` automatically.
* Changes take effect instantly without needing to log out.