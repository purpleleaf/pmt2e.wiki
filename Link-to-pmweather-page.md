# ⛅ pmweather (PMT2e Weather Agent)

`pmweather` is a unified, multilingual, and highly accurate weather monitor for your panel. It relies on the free Open-Meteo API and uses `jq` to parse data dynamically. 

It comes with a smart GUI that helps you search for your exact location (via OpenStreetMap) and allows you to customize measurement units and icon styles (coloured or monochrome). The script fully translates its output based on your system language.

---

## 📦 1. Dependencies

To use all the features of `pmweather`, ensure the following packages are installed on your system:
* `curl` (to fetch data from Open-Meteo and OpenStreetMap)
* `jq` (essential for parsing JSON API responses and the translation map)
* `jgmenu` (for the interactive menu)
* `yad` (for the location search tool and forecast GUI)
* `dunstify` (or compatible daemon, for rich notifications)

---

## 🚩 2. Available Flags

Just like the other modules, separate the polling output from your mouse interactions.

### Output Flags (For Panel Polling)
* `-i` : Outputs the absolute path to a weather SVG icon (e.g., cloudy, sunny). **[DEFAULT]**
* `-t` : Outputs plain text description (e.g., `Clear`, `Rain`).
* `-f` : Outputs a weather-aware Nerd Font glyph (e.g., 󰖙, 󰖖).

### Action Flags (For Mouse Clicks)
* `-n` : Trigger a rich desktop notification with current weather details (humidity, wind) and today's forecast.
* `-F` : Open a `yad` GUI displaying the detailed 3-day forecast with icons.
* `-c` : Open the Configuration GUI (to search for your city, change units, and set icon styles).
* `-m` : Open the interactive `jgmenu` to access all the tools above.
* `-h` : Show the help message in the terminal.

---

## 🖥️ 3. The Output System (Displaying Data)

To display the current weather on your panel, set up the polling output. On the very first run, if the script isn't configured, it will prompt you with the `yad` location search GUI automatically.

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
```ini
module("pmweather") {
    Command = "pmweather -i"
}
```

---

## 🖱️ 4. The Interaction System (Mouse Clicks & Menus)

Bind your mouse clicks to view forecasts or change settings. We recommend `-m` for a complete menu, `-n` for a quick notification glance, and `-F` for the full 3-day forecast.

**Example for `tint2`:** Add the click commands to your block:
```ini
#-------------------------------------
# Executor 1 (Weather)
execp = pmweather -i
left_click = pmweather -m
middle_click = pmweather -n
right_click = pmweather -F
```

**Example for `Waybar`:**
```json
"custom/pmweather": {
    "exec": "pmweather -f",
    "on-click": "pmweather -m",
    "on-click-middle": "pmweather -n",
    "on-click-right": "pmweather -F"
}
```

**Example for `sfwbar`:**
```ini
module("pmweather") {
    Command = "pmweather -i"
    Action[LeftClick] = "pmweather -m"
    Action[MiddleClick] = "pmweather -n"
    Action[RightClick] = "pmweather -F"
}
```

---

## 🧩 5. Putting it all together: Complete Integration

Since the weather does not change every second, querying the API too often will result in a temporary ban from Open-Meteo. **We highly recommend a polling interval of 1800 seconds (30 minutes) or 3600 seconds (1 hour).**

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
*(⚠️ **Remember:** If you use `-t` or `-f` instead of `-i`, you must set `execp_has_icon = 0` and remove `execp_cache_icon`).*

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
Note that sfwbar uses milliseconds for its interval (1800000 ms = 30 minutes).
```ini
module("pmweather") {
    Command = "pmweather -i"
    Interval = 1800000
    Action[LeftClick] = "pmweather -m"
    Action[MiddleClick] = "pmweather -n"
    Action[RightClick] = "pmweather -F"
}
```

---

## ⚙️ 6. Advanced Configuration & Geocoding

`pmweather` takes the hassle out of finding your precise coordinates. Simply run:
```bash
pmweather -c
```

This opens the Settings GUI where you can:
1. Type the name of your city (e.g., "Paris" or "Tokyo").
2. The script will query OpenStreetMap and present a list of exact matches with their Latitude and Longitude.
3. Select your location from the list to lock it in.

From this GUI, you can also customize:
* **Temperature Unit:** Celsius or Fahrenheit
* **Wind Speed Unit:** km/h, m/s, mph, or knots
* **Precipitation Unit:** mm or inch
* **Icon Style:** Choose between Coloured or Monochrome themes for both the panel and notifications.

All settings are securely stored in `~/.config/pmt2e/pmweather.conf`.