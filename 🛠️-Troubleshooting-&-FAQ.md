Even the "Poor Man" needs a doctor sometimes. Here is how to fix the most common issues with the **pmt2e** suite.

---

# ❓ 1. Common Issues & Solutions

| Problem | Potential Cause | Quick Solution |
| :--- | :--- | :--- |
| **Icons are missing** | Wrong path or missing files | Ensure SVGs are in `/usr/share/pmt2e/icons/`. |
| **Weather/Updates not loading** | Missing dependencies | Install `jq` and `curl`. They are essential for JSON APIs. |
| **Config GUI won't open** | Stale Lock file | A previous instance crashed. Run `rm /tmp/pm*_gui.lock`. |
| **Waybar not refreshing** | Signal mismatch | Ensure the `signal` in Waybar matches the script `.conf`. |
| **Volume "N/A"** | ALSA Channel mismatch | Run `pmvolume -c` and select the correct channel (Master/PCM). |

---

# 🔒 2. The GUI Lock System
To prevent opening multiple configuration windows, each script creates a temporary file in `/tmp/` when a GUI (Yad) is active.
* If a script refuses to open a window even if no other is visible, run:
```bash
rm /tmp/pm*_gui.lock
```

---

# 📡 3. Understanding Real-Time Signals
Scripts like `pmvolume`, `pmbrightness`, and `pmupdater` send a real-time "poke" to Waybar and sfwbar to refresh the UI instantly.
* **Waybar:** Uses `pkill -RTMIN+n`. Check your `config.json` for the `"signal": n` value.
* **sfwbar:** Uses a similar logic with its own RTMIN signals.
* If the panel doesn't update immediately after scrolling or clicking, check if the signal numbers match between the script's configuration file and your panel config.

---

# 🐧 4. Backlight & Power Permissions
If `pmbrightness` or `pmbattery` fail to read/set data:
* **Permissions:** Ensure your user is part of the `video` or `backlight` group.
* **Light SUID:** If using the `light` backend, you might need to set the SUID bit:
```bash
sudo chmod +s /usr/bin/light
```
* **ACPI:** Ensure the `acpi` package is installed and your kernel supports ACPI power management.