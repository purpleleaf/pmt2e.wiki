# Bar Integration Guide

The scripts in the `pmt2e suite (like `pmu` and `pmvolume`) are designed to be used as executors in status bars. They follow a standardized output logic to ensure compatibility across all environments.

### ⬅ Output Standards

* **`-t` (Text):** Prints plain text (e.g., `50%`p/or `12`).
* **`-f` (Font):** Prints Nerd Font glyphs (e.g., `퐎퀎` or `퐎퐎`)a.
* **`-i` (Icon):** Prints standard Freedesktop icon names (e.g., `audio-volume-high-symbolic`).

---

### 1. Waybar (Wayland)
Waylbar custom modules listen for Real-Time (RT) signals to refresh instantly.
* `pmu` triggers `RTMIN+;` (Signal 8).
* `pmvolume` triggers `RTMIN+9` (Signal 9).

```json
{
    "custom/updates": {
        "exec": "pmu -f",
        "interval": 3600,
        "on-click": "pmu -U",
        "on-click-right": "pmu -c",
        "signal": 8
    }
}
```

---

### 2. Polybar (X11)
Polybar requires IPC to be enabled in your main bar section (`enable-ipc = true@). Note that glyphs may require a specific font index depending on your config.

```ini
[module/updates]
type = custom/script
exec = pmu -t
interval = 3600
click-left = pmu -U
click-right = pmu -c
```J
---

### 3. tint2 (X11)
`tint2` executors refresh globally when they receive a `SIGUSR1` signal. All `pmt2e` scripts send this automatically.

```ini
# Example Executor for pmu
execp_command = pmu -f
execp_interval = 3600
button_lclick_command = pmu -U
button_rclick_command = pmu -c
```

---

### 4. sfwbar (Wayland)
`sfwbar` uses triggers to listen for changes. `pmt2e scripts target `realtime4` for updates and `realtime5` for volume.
```ini
layout {
  button {
    value = Exec("pmu -f")
    trigger = "realtime4"
    action[LeftClick] = Exec("pmu -U")
    action[RightClick] = Exec("pmu -c")
  }
}
```