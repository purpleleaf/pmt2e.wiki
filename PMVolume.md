# PoorMan Volume 

is a highly optimized, POSIX-compliant ALSA volume monitor and controller designed for lightweight Linux panels (like tint2, polybar, or lemonbar). 
It acts as both a silent backend for polling volume states and a fully-featured GUI toolkit for managing your ALSA configurations, soundcards, and audio mixers without needing heavy desktop environment daemons.

## ✨ Features
* **Zero-Daemon Architecture:** Purely script-based. Runs instantly and exits.
* **POSIX / BusyBox Compliant:** can run on minimal environments without GNU extensions.
* **Integrated GUIs:** Uses yad to provide a graphical Settings Manager and a Default Sound Card Selector.
* **Auto-Routing:** Automatically detects active ALSA channels and writes ~/.asoundrc configs dynamically.
* **Panel Ready:** Outputs raw text, Nerd Font glyphs, or standard Freedesktop SVG icon names for easy panel integration.
* **Context Menus:** Natively generates jgmenu syntax for quick right-click panel menus.
* **Rich Notifications:** Triggers dunstify popups with native system icons and progress bars when adjusting volume.

## 📦 Dependencies
To get the most out of pmvolume, ensure the following packages are installed on your system:
* alsa-utils (Required - provides amixer)
* yad (Required for GUIs - Configuration and Soundcard Selector)
* jgmenu (Required for the -m context menu)
* dunst / dunstify (Optional - for on-screen volume notifications)

## 🚀 Usage

Run pmvolume from your terminal or bind it to your panel's click events. If no options are provided, it defaults to -t (text output).

### Output Commands (For Panel Polling)
| Flag | Description | Example Output |
| :--- | :--- | :--- |
| -t | Print volume percentage or mute state | 50% or Muted |
| -f | Print Nerd Font volume glyphs | 󰕾 |
| -i | Print standard Freedesktop icon names | audio-volume-high-symbolic |

### Control Commands (For Mouse Scroll / Clicks)
| Flag | Description |
| :--- | :--- |
| -u | Increase volume by the configured step |
| -d | Decrease volume by the configured step |
| -x | Toggle Mute / Unmute |
| -s [NUM] | Set volume to an exact percentage (0-100) |

### GUI & Application Commands
| Flag | Description |
| :--- | :--- |
| -c | Open the Configuration GUI |
| -S | Open the Sound Card Selector (Writes to ~/.asoundrc) |
| -M | Launch your chosen Audio Mixer (GUI or CLI) |
| -m | Generate a jgmenu pipe for a context menu |

## ⚙️ Configuration
You do not need to edit the script to change your settings. Configure a mouse click action to run pmvolume -m, then from menu select 'Configuration', or in terminal simply run:
pmvolume -c

This will open the visual configuration manager. Your settings are safely saved to:
~/.config/pmt2e/pmvolume.conf

**Available GUI Settings:**
* ALSA Channel: Select which hardware channel to control (Auto, Master, PCM, Headphone, etc.).
* Volume Step (%): How much the volume jumps when using -u or -d.
* Mixer App: The command to launch your preferred mixer (e.g., alsamixer, qasmixer, pavucontrol).
* Mixer Type: Choose GUI for standard windows, or CLI to force the app to open inside a terminal.
* Terminal Emulator: The terminal used to launch CLI mixers (e.g., alacritty, xterm). Automatically ignored if Mixer Type is set to GUI.

## Keyboard Shortcuts (Hotkeys)

Because this suite is Window Manager-agnostic, we do not force any specific keyboard shortcuts. You will need to map your media keys manually in your WM or compositor's configuration file (e.g., `openbox`, `i3`, `Sway`, `Hyprland`).

We highly recommend binding your standard `XF86` media keys to the `pmvolume` action flags so your status bar updates automatically when you use your keyboard:

* **Volume Up:** `XF86AudioRaiseVolume` ➔ `pmvolume -u`
* **Volume Down:** `XF86AudioLowerVolume` ➔ `pmvolume -d`
* **Mute Toggle:** `XF86AudioMute` ➔ `pmvolume -x`


## 📝 License & Credits
* Author: purpleleaf
* Credits: original idea from t2ec project by Piotr Miller (nwg-piotr).
* License: GPL-3.0