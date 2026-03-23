# 🛠️ PMT2e Network Agent - Manual

`pmnetwork` is a lightweight, strict-verticality network monitor for your panel. It automatically detects your active connection (Wired or WiFi) and translates the signal strength into dynamic icons or Nerd Font glyphs. 

It natively supports both **Linux** (`iproute2`) and **BSD** (`ifconfig`/`route`) architectures, making it incredibly versatile. It also features a built-in configuration tool to bridge the panel with your favorite Network Manager (GUI or CLI).

---

## 📦 1. Dependencies

To use all the features of `pmnetwork`, ensure the following packages are installed depending on your OS:

**For Linux Systems:**
* `iproute2` (provides the `ip` command)
* `iw` (for WiFi signal and SSID detection)

**For BSD Systems:**
* `ifconfig` and `route` (usually pre-installed base utilities)

**Universal (Required for UI):**
* `jgmenu` (for the interactive menu)
* `yad` (for the configuration dialogs)
* `dunstify` (or compatible daemon, for rich network notifications)

---

## 🚩 2. Available Flags

Remember the core rule: use Output flags for the panel polling, and Action flags for your mouse clicks.

### Output Flags (For Panel Polling)
* `-t` : Outputs short text (e.g., `Net: WiFi`). [DEFAULT]
* `-f` : Outputs a signal-aware Nerd Font glyph (e.g., 󰤨, 󰈀).
* `-i` : Outputs the absolute path to a signal-aware SVG icon.

### Action Flags (For Mouse Clicks)
* `-n` : Trigger a rich desktop notification (IP, DNS, SSID, RSSI).
* `-m` : Open the interactive `jgmenu` for quick diagnostics.
* `-M` : Launch your configured Network Manager application.
* `-P` : Run a quick 4-packet Ping Test (1.1.1.1) in your terminal.
* `-c` : Open the GUI configuration tool.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the network status on your panel, start by defining the output flag. Choose **one** output format (`-i`, `-t`, or `-f`).

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Network)
execp = pmnetwork -i
```

**Example for `Waybar`:**
```json
"custom/pmnetwork": {
    "exec": "pmnetwork -f"
}
```

**Example for `sfwbar`:**
```iconconfig
# In sfwbar, define the command before the layout
define NetIcon = Exec("pmnetwork -i")
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to `pmnetwork`'s action flags. A common setup uses `-m` for the menu, `-n` for details, and `-M` for the manager.

**Example for `tint2`:**
```ini
left_click = pmnetwork -m
middle_click = pmnetwork -n
right_click = pmnetwork -M
```

**Example for `Waybar`:**
```json
"on-click": "pmnetwork -m",
"on-click-middle": "pmnetwork -n",
"on-click-right": "pmnetwork -M"
```

**Example for `sfwbar`:**
```iconconfig
action[Click] = "pmnetwork -m"
action[MiddleClick] = "pmnetwork -n"
action[RightClick] = "pmnetwork -M"
```

---

## 🧩 5. Putting it all together: Complete Integration

Since network status changes frequently, a short polling interval of **2 seconds** is recommended.

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Network)
execp = pmnetwork -i
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmnetwork -m
middle_click = pmnetwork -n
right_click = pmnetwork -M
```

### Complete `Waybar` block:
```json
"custom/pmnetwork": {
    "exec": "pmnetwork -f",
    "interval": 2,
    "on-click": "pmnetwork -m",
    "on-click-middle": "pmnetwork -n",
    "on-click-right": "pmnetwork -M",
    "tooltip": false
}
```

### Complete `sfwbar` block:
Sfwbar uses milliseconds (2000ms = 2 seconds).
```iconconfig
layout {
  label {
    value = NetIcon
    style = "network_style"
    interval = 2000
    action[Click] = "pmnetwork -m"
    action[MiddleClick] = "pmnetwork -n"
    action[RightClick] = "pmnetwork -M"
  }
}
```

---

## ⚙️ 6. Advanced Configuration (Choosing your Manager)

`pmnetwork` is manager-agnostic. Link it to `nm-connection-editor`, `iwgtk`, `nmtui`, or any other tool via the configuration GUI:

```bash
pmnetwork -c
```

This dialog allows you to configure:
1. **Manager App:** The command to launch (e.g., `nmtui`).
2. **Manager Type:** `GUI` (standalone) or `CLI` (runs inside a terminal).
3. **Terminal Emulator:** Required for CLI tools and the Ping Test (`-P`).

Settings are saved to `~/.config/pmt2e/pmnetwork.conf`.