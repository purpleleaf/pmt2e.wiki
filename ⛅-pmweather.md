# 🌤️ PMT2e Weather Agent - Manual

`pmweather` is a unified, multilingual, and highly accurate weather monitor for your panel. It relies on the free Open-Meteo API and uses `jq` to parse data dynamically. 

It comes with a smart GUI that helps you search for your exact location (via OpenStreetMap) and allows you to customize measurement units and icon styles (coloured or monochrome). The script fully translates its output based on your system language.

---

## 📦 1. Dependencies

To use all the features of `pmweather`, ensure the following packages are installed on your system:
* `curl` (to fetch data from Open-Meteo and OpenStreetMap)
* `jq` (essential for parsing JSON API responses)
* `jgmenu` (for the interactive menu)
* `yad` (for the location search tool and forecast GUI)
* `dunstify` (or compatible daemon, for rich notifications)

---

## 🚩 2. Available Flags

Just like the other modules, separate the polling output from your mouse interactions.

### Output Flags (For Panel Polling)
* `-i` : Outputs the absolute path to a weather SVG icon. **[DEFAULT]**
* `-t` : Outputs plain text description (e.g., `Clear`, `Rain`).
* `-f` : Outputs a weather-aware Nerd Font glyph (e.g., 󰖙, 󰖖).

### Action Flags (For Mouse Clicks)
* `-n` : Trigger a rich desktop notification with current weather and today's forecast.
* `-F` : Open a `yad` GUI displaying a detailed 3-day forecast.
* `-c` : Open the Configuration GUI (search city, change units, set styles).
* `-m` : Open the interactive `jgmenu`.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the current weather on your panel, set up the polling output. Choose **one** output format (`-i`, `-t`, or `-f`).

**Example for `tint2`:**
```ini
#-------------------------------------
# Executor 1 (Weather)
execp = pmweather -i
```

**Example for `Waybar`:**
```json
"custom/pmweather": {
    "exec": "pmweather -f"
}
```

**Example for `sfwbar`:**
```iconconfig
# In sfwbar, define the command before the layout
define WeatherIcon = Exec("pmweather -i")
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to view forecasts or change settings. We recommend `-m` for a complete menu, `-n` for a quick glance, and `-F` for the full forecast.

**Example for `tint2`:**
```ini
left_click = pmweather -m
middle_click = pmweather -n
right_click = pmweather -F
```

**Example for `Waybar`:**
```json
"on-click": "pmweather -m",
"on-click-middle": "pmweather -n",
"on-click-right": "pmweather -F"
```

**Example for `sfwbar`:**
```iconconfig
action[Click] = "pmweather -m"
action[MiddleClick] = "pmweather -n"
action[RightClick] = "pmweather -F"
```

---

## 🧩 5. Putting it all together: Complete Integration

Since weather data doesn't change every second, we highly recommend a polling interval of **1800 seconds** (30 minutes) or **3600 seconds** (1 hour).

### Complete `tint2` block:
```ini
#-------------------------------------
# Executor 1 (Weather)
execp = pmweather -i
execp_interval = 1800
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmweather -m
middle_click = pmweather -n
right_click = pmweather -F
```

### Complete `Waybar` block:
```json
"custom/pmweather": {
    "exec": "pmweather -f",
    "interval": 1800,
    "on-click": "pmweather -m",
    "on-click-middle": "pmweather -n",
    "on-click-right": "pmweather -F",
    "tooltip": false
}
```

### Complete `sfwbar` block:
Sfwbar uses milliseconds (1800000ms = 30 minutes).
```iconconfig
layout {
  label {
    value = WeatherIcon
    style = "weather_style"
    interval = 1800000
    action[Click] = "pmweather -m"
    action[MiddleClick] = "pmweather -n"
    action[RightClick] = "pmweather -F"
  }
}
```

---

## ⚙️ 6. Advanced Configuration & Geocoding

`pmweather` takes the hassle out of finding your precise coordinates. Simply run:
```bash
pmweather -c
```

This opens the Settings GUI where you can:
1. **Search City:** Type your city (e.g., "Paris") to fetch coordinates via OpenStreetMap.
2. **Customize Units:**
    * **Temperature:** Celsius or Fahrenheit.
    * **Wind Speed:** km/h, m/s, mph, or knots.
    * **Precipitation:** mm or inch.
3. **Icon Style:** Toggle between Coloured or Monochrome themes.

All settings are stored in `~/.config/pmt2e/pmweather.conf`.