# The **pmt2e** 

suite is designed to be "style-agnostic." Whether you love colorful Material icons or minimalist Nerd Font glyphs, you can change the look of your panel in seconds.

---

## 🖼️ 1. Working with SVG Icons
By default, scripts with the `-i` flag look for icons in:
`/usr/share/pmt2e/icons/` (or specific subfolders for weather).

* **To change a theme:** Simply overwrite the SVGs in that folder with your own, keeping the same filenames.
* **Pro Tip:** If you prefer monochrome icons, many scripts (like `pmweather` and `pmbattery`) have a built-in toggle in the **Settings GUI (`-c`)** to switch between "Coloured" and "Monochrome" subdirectories.

---

## 🔡 2. Nerd Fonts & Glyphs
If you use the `-f` flag, the scripts output high-quality Unicode glyphs. To see them correctly, ensure your panel is using a **Nerd Font** (e.g., *JetBrainsMono Nerd Font*).

### How to colorize Glyphs
Since the output is text, you can use your panel's native markup to add colors:

**For `tint2` (Pango Markup):**
In your `tint2rc`, ensure `execp_markup = 1` is set. You can then wrap the output in colors:
```ini
# Example: Custom coloring via sed in tint2rc
execp = pmbattery -f | sed 's/.*/<span foreground="#ff8800">&<\/span>/'
```

**For `Waybar` (CSS Styles):**
Target the specific module in your `style.css`:
```css
#custom-pmvolume {
    color: #00ff00; /* Neon Green */
}
```

---

## 🔔 3. Notification Styles
All scripts use `dunstify` for popups. You can customize the look of these alerts (width, colors, progress bar style) by editing your `dunstrc` file.
* Our scripts use the `stack-tag` (e.g., `volume`, `brightness`) so that new notifications replace old ones instead of filling up your screen.
* The progress bars in notifications (for Volume and Brightness) are handled natively by Dunst via the `value` hint.