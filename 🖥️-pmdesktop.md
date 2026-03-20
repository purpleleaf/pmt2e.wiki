# PMT2e Workspace Agent

is a workspace manager designed to switch and manage virtual desktops. While it works with any window manager via `wmctrl`, it features special deep integration for **Openbox**, allowing you to change the total number of available desktops persistently by modifying your `rc.xml` configuration on the fly.

---

## 📦 1. Dependencies

To use all the features of `pmdesktop`, ensure the following packages are installed:
* **wmctrl** (Essential for interacting with the Window Manager)
* **jgmenu** (For the interactive workspace switcher menu)
* **yad** (For the "Desktop Settings" GUI)

---

## 🚩 2. Available Flags

`pmdesktop` allows you to navigate workspaces using the mouse wheel (Up/Down) or select them directly via a menu.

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

Set up the polling output to see which workspace you are currently on. 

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
```ini
module("pmdesktop") {
    Command = "pmdesktop -i"
}
```

---

## 🖱️ 4. The Interaction System (Clicks & Mouse Wheel)

The best way to use `pmdesktop` is to map the mouse wheel for fast switching between workspaces and the middle click for a visual menu.

**Example for `tint2`:** Add the interaction commands:
```ini
#-------------------------------------
# Executor 1 (Workspace)
execp = pmdesktop -t
middle_click = pmdesktop -m
right_click = pmdesktop -G
scroll_up = pmdesktop -u
scroll_down = pmdesktop -d
```

**Example for `Waybar`:**
```json
"custom/pmdesktop": {
    "exec": "pmdesktop -f",
    "on-click-middle": "pmdesktop -m",
    "on-click-right": "pmdesktop -G",
    "on-scroll-up": "pmdesktop -u",
    "on-scroll-down": "pmdesktop -d"
}
```

**Example for `sfwbar`:**
```ini
module("pmdesktop") {
    Command = "pmdesktop -i"
    Action[MiddleClick] = "pmdesktop -m"
    Action[RightClick] = "pmdesktop -G"
    Action[ScrollUp] = "pmdesktop -u"
    Action[ScrollDown] = "pmdesktop -d"
}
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
```ini
module("pmdesktop") {
    Command = "pmdesktop -i"
    Interval = 1000
    Action[MiddleClick] = "pmdesktop -m"
    Action[RightClick] = "pmdesktop -G"
    Action[ScrollUp] = "pmdesktop -u"
    Action[ScrollDown] = "pmdesktop -d"
}
```

---

## ⚙️ 6. Advanced Management: The Workspace Menu

`pmdesktop` features two powerful management tools:

### The Switcher Menu (`-m`)
Triggering `pmdesktop -m` opens a dynamic `jgmenu` that detects how many desktops you have. It shows a list where the current workspace is marked with a "●" and the others with a "○", allowing to switch to another desktop. It also provides a shortcut to the GUI settings.

### Desktop Settings GUI (`-G`)
If you are using **Openbox**, running `pmdesktop -G` launches a `yad` form that allows you to change the total number of desktops (up to 10). 

* It automatically finds your `~/.config/openbox/rc.xml`.
* It updates the `<number>` tag within the `<desktops>` section.
* It triggers `openbox --reconfigure` instantly so the changes take effect without logging out.