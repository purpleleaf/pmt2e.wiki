# Bar Integration Guide

The scripts in the `pmt2e suite (like `pmu` and `pmvolume`) are designed to be used as executors in status bars. They follow a standardized output logic to ensure compatibility across all environments.

### ⬅ Output Standards

* **`-t` (Text):** Prints plain text (e.g., `50%`p/or `12`).
* **`-f` (Font):** Prints Nerd Font glyphs (e.g., `󰕾` or `퐎퐎`)a.
* **`-i` (Icon):** Prints standard Freedesktop icon names (e.g., `audio-volume-high-symbolic`).

---

### 1. Waybar (Wayland)
Waylbar custom modules listen for Real-Time (RT) signals to refresh instantly.
* `pmu` triggers `RTMIN+8` (Signal 8).
* `pmvolume` triggers `RTMIN+9` (Signal 9).

```json
{
    "custom/updates": {
        "exec": "pmu -f",
        "interval": 3600,
        "on-click": "pmu -m",
        "on-click-right": "pmu -n",
        "signal": 8
    }
}
```

---

### 2. tint2 (X11)
`tint2` executors refresh globally when they receive a `SIGUSR1` signal. All `pmt2e` scripts send this automatically.

```ini
# Example Executor for pmu
execp_command = pmu -f
execp_interval = 3600
button_lclick_command = pmu -m
button_rclick_command = pmu -n
```

---

### 3. sfwbar (Wayland)
`sfwbar` uses triggers to listen for changes from Real-Time (RT) signals.
* `pmu` triggers `realtime4` (Signal 4).
* `pmvolume` triggers `realtime5` (Signal 5).
```ini
layout {
  button {
    value = Exec("pmu -f")
    trigger = "realtime4"
    action[LeftClick] = Exec("pmu -m")
    action[RightClick] = Exec("pmu -n")
  }
}
```