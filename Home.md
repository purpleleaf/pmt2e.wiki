# ⚙️ General Usage & Core Concepts

Welcome to the **pmt2e** ecosystem! Because all our scripts share the same underlying logic, once you learn how to configure one script, you know how to use them all.

This page explains the universal flags and the basic concepts you need to integrate `pmupdater`, `pmvolume`, `pmweather`, and the others into your panel.

---

## 🖥️ 1. The Output System (Displaying Data)

To display information on your panel (like `tint2`, `Waybar`, or `sfwbar`), the script must run in the background (polling). You must configure your panel to execute the script using **only one** of the three output flags. 

These flags tell the script *how* to format the output for the bar:

* **`-i` (Icon):** The script outputs the absolute path to an image file (e.g., an SVG or PNG icon) or a standard icon name. This is the standard choice for `tint2` image executors. 
    * *(⚠️ **Waybar Users:** This flag is useless for Waybar, as its custom modules cannot dynamically render image paths. Use the `-f` flag instead).*
* **`-t` (Text):** The script outputs plain, human-readable text (e.g., `Vol: 50%` or `Temp: 22°C`). Perfect for minimalist setups or text-only panel modules.
* **`-f` (Font Glyph):** The script outputs a specific character/icon from a **Nerd Font** (e.g., 󰕾, 󰃠). This output mode was created specifically to provide scalable "icons" for panels like **Waybar** that handle text better than external images.
    * *Note:* To use this, you must have a Nerd Font installed on your system and set as the active font for that specific executor/module in your panel's settings.

**Example for `tint2`:**
* **If using the `tint2conf` GUI:** Go to your Executor settings and type `pmvolume -i` in the **Command** field.
* **If editing `tint2rc` manually:** Start defining your executor block:
```ini
#-------------------------------------
# Executor 1
execp = pmvolume -i
```

**Example for `Waybar`:**
*(Using a Font Glyph `-f` instead of an icon)*
```json
"custom/pmvolume": {
    "exec": "pmvolume -f",
    "interval": 2
}
```

**Example for `sfwbar`:**
*(sfwbar can handle both icons and text depending on the widget type)*
```ini
module("pmvolume") {
    Command = "pmvolume -i"
}
```

---

## 🖱️ 2. The Interaction System (Mouse Clicks & Menus)

Showing data is only half the job. To interact with the modules, you need to bind your panel's mouse click events to the **Action flags**.

The most important and universal action flag is **`-m` (Menu)**.
When you bind a mouse click (left, right, or middle) to `scriptname -m`, it will launch a lightweight, interactive `jgmenu` or a `yad` GUI. From there, you can access settings, view detailed information, or trigger specific actions without touching the terminal.

**Example for `tint2`:**
* **If using the `tint2conf` GUI:** Keep the Command field as before, and type `pmvolume -m` in the **Left click command** field.
* **If editing `tint2rc` manually:** Add the click command to your block:
```ini
#-------------------------------------
# Executor 1
execp = pmvolume -i
left_click = pmvolume -m
```

**Example for `Waybar`:**
```json
"custom/pmvolume": {
    "exec": "pmvolume -f",
    "interval": 2,
    "on-click": "pmvolume -m"
}
```

**Example for `sfwbar`:**
```ini
module("pmvolume") {
    Command = "pmvolume -i"
    Action[LeftClick] = "pmvolume -m"
}
```

---

## 🎛️ 3. Advanced Controls: Mouse Wheel & Multimedia Keys

Some scripts in the pmt2e family (specifically `pmvolume` and `pmbrightness`) are designed to be highly dynamic:

* **Mouse Wheel:** You can bind the scroll wheel over the panel icon to raise or lower the volume/brightness smoothly.
* **Keyboard Shortcuts:** You can map the scripts directly to your laptop's multimedia keys (e.g., `XF86AudioRaiseVolume`) in your Window Manager's configuration file (like `rc.xml` for Openbox). 

*Example of a mouse wheel binding in `tint2`:*
* **If using the `tint2conf` GUI:** Add `pmvolume -u` in the **Scroll up command** field, and `pmvolume -d` in the **Scroll down command** field.
* **If editing `tint2rc` manually:** Add the scroll actions to your block:
```ini
#-------------------------------------
# Executor 1
execp = pmvolume -i
left_click = pmvolume -m
scroll_up = pmvolume -u
scroll_down = pmvolume -d
```

*Example of a mouse wheel binding in `Waybar`:*
```json
"custom/pmvolume": {
    "exec": "pmvolume -f",
    "interval": 2,
    "on-click": "pmvolume -m",
    "on-scroll-up": "pmvolume -u",
    "on-scroll-down": "pmvolume -d"
}
```

*Example of a mouse wheel binding in `sfwbar`:*
```ini
module("pmvolume") {
    Command = "pmvolume -i"
    Action[LeftClick] = "pmvolume -m"
    Action[ScrollUp] = "pmvolume -u"
    Action[ScrollDown] = "pmvolume -d"
}
```

---

## 🧩 4. Putting it all together: A complete `tint2` executor block
If you are editing `tint2rc` manually, a fully configured executor requires a few extra standard variables to tell `tint2` how to handle the icon and the polling interval. Here is a complete block you can use as a template:

```ini
#-------------------------------------
# Executor 1
execp = pmvolume -i
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 1
left_click = pmvolume -m
scroll_up = pmvolume -u
scroll_down = pmvolume -d
```
*(⚠️ **Crucial Note:** The variables `execp_has_icon` and `execp_cache_icon` must be set to `1` **only** if you are using the `-i` flag. If you prefer to output text (`-t`) or font glyphs (`-f`), you must set `execp_has_icon = 0` and remove `execp_cache_icon`, otherwise `tint2` will fail to display the output).*

---

## 📚 5. Script-Specific Documentation

While the concepts above apply to the entire toolkit, each script has its own unique features, specific action flags (like `-u` for up, `-d` for down), and required dependencies.

For detailed instructions, specific configurations, and a full list of available commands, please check the dedicated Wiki page for each component:

* [pmupdater Configuration](Link-to-pmupdater-page)
* [pmweather Configuration](Link-to-pmweather-page)
* [pmbattery Configuration](Link-to-pmbattery-page)
* [pmvolume Configuration](Link-to-pmvolume-page)
* [pmbrightness Configuration](Link-to-pmbrightness-page)
* [pmnetwork Configuration](Link-to-pmnetwork-page)
* [pmdesktop Configuration](Link-to-pmdesktop-page)

*Tip: You can always run `scriptname -h` in your terminal to instantly read the built-in help manual.*