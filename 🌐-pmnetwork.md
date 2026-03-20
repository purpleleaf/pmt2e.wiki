#PMT2e Network Agent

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
* `-t` : Outputs short text (e.g., `Net: WiFi` or `Net: Wired`). [DEFAULT]
* `-f` : Outputs a signal-aware Nerd Font glyph (e.g., 󰤨, 󰈀).
* `-i` : Outputs the absolute path to a signal-aware SVG icon.

### Action Flags (For Mouse Clicks)
* `-n` : Trigger a rich desktop notification showing IP, DNS, Gateway, SSID, and RSSI quality.
* `-m` : Open the interactive `jgmenu` for quick diagnostics and tools.
* `-M` : Launch your configured Network Manager application.
* `-P` : Run a quick 4-packet Ping Test (1.1.1.1) in your terminal.
* `-c` : Open the GUI configuration tool to set up your Network Manager and Terminal.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the network status on your panel, start by defining the output flag.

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
```ini
module("pmnetwork") {
    Command = "pmnetwork -i"
}
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Now, bind your mouse clicks to `pmnetwork`'s action flags. A common setup is to use `-m` for the quick menu, `-n` for notification details, and `-M` to launch the full network manager.

**Example for `tint2`:** Add the click commands to your block:
```ini
#-------------------------------------
# Executor 1 (Network)
execp = pmnetwork -i
left_click = pmnetwork -m
middle_click = pmnetwork -n
right_click = pmnetwork -M
```

**Example for `Waybar`:**
```json
"custom/pmnetwork": {
    "exec": "pmnetwork -f",
    "on-click": "pmnetwork -m",
    "on-click-middle": "pmnetwork -n",
    "on-click-right": "pmnetwork -M"
}
```

**Example for `sfwbar`:**
```ini
module("pmnetwork") {
    Command = "pmnetwork -i"
    Action[LeftClick] = "pmnetwork -m"
    Action[MiddleClick] = "pmnetwork -n"
    Action[RightClick] = "pmnetwork -M"
}
```

---

## 🧩 5. Putting it all together: Complete Integration

Since network status (especially WiFi signal) changes frequently, a short polling interval of **2 seconds** is recommended. Here are the fully configured blocks.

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
*(⚠️ **Remember:** If you use `-t` or `-f` instead of `-i`, you must set `execp_has_icon = 0` and remove `execp_cache_icon`).*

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
Note that sfwbar uses milliseconds for its interval (2000 ms = 2 seconds).
```ini
module("pmnetwork") {
    Command = "pmnetwork -i"
    Interval = 2000
    Action[LeftClick] = "pmnetwork -m"
    Action[MiddleClick] = "pmnetwork -n"
    Action[RightClick] = "pmnetwork -M"
}
```

---

## ⚙️ 6. Advanced Configuration (Choosing your Manager)

`pmnetwork` does not force you to use a specific connection manager. You can easily link it to `nm-connection-editor`, `iwgtk`, `nmtui`, or any other tool.

Simply run the configuration GUI from your terminal (or via the `jgmenu`):
```bash
pmnetwork -c
```

This will open a `yad` dialog where you can configure:
1. **Manager App:** The command to launch your manager (e.g., `nmtui`).
2. **Manager Type:** Choose `GUI` (for graphical apps) or `CLI` (for terminal-based apps).
3. **Terminal Emulator:** Required if you use a CLI manager or want to use the Ping Test (`-P`). The script will attempt to auto-detect your terminal, but you can override it here.

Settings are saved automatically to `~/.config/pmt2e/pmnetwork.conf`.