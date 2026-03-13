# PoorMan Update Executor 

is a lightweight, POSIX-compliant system update monitor and notifier. It is designed to live in a panel (like tint2 or polybar) and provide a non-intrusive way to track pending system updates, check for new ones, and launch your preferred update manager.

## ✨ Features
* **Multi-Backend Support:** Works with standard package managers (apt, pacman, etc.) and is easily extensible.
* **Smart Polling:** Designed to be called by panel timers without causing system lag or locking the package manager.
* **One-Click Updates:** Launch your terminal-based or GUI-based update manager directly from your panel.
* **Notification Ready:** Integrated with `dunstify` to alert you when new updates are discovered.
* **Panel Optimized:** Provides raw text and Nerd Font icons (`󰚰`) to display the current update count.
* **POSIX / BusyBox Compliant:** Zero dependencies on Bash-specific features; runs on the lightest of shells.

## 📦 Dependencies
* `yad` (Required for the configuration and information dialogs)
* `dunst` / `dunstify` (Optional - for update notifications)
* Your system's package manager (e.g., `apt`, `pacman`, `dnf`)

## 🚀 Usage

`pmu` is usually invoked by your panel to display the status, or by a click event to perform an action.

### Status Commands
| Flag | Description | Example Output |
| :--- | :--- | :--- |
| `-t` | Print the number of pending updates | `12` |
| `-f` | Print Nerd Font glyph and update count | `󰚰 12` |
| `-i` | Print status icon name | `system-software-update` |

### Action Commands
| Flag | Description |
| :--- | :--- |
| `-u` | Run the system update check (syncs repos) |
| `-U` | Launch the configured Update Manager / Terminal |
| `-c` | Open the **Configuration GUI** |
| `-h` | Show help message |

## ⚙️ Configuration

`pmu` is designed to be zero-configuration and will automatically detect your Terminal, Package Manager, and AUR helper (on Arch Linux).

### Graphical Setup
Run `pmu -c` to open the visual configuration manager. 

### Advanced Manual Setup
For custom commands or unsupported distributions (like NixOS or XBPS), you can manually edit:
`~/.config/pmt2e/pmu.conf`

**Key Variables:**
* `terminal`: Override the auto-detected terminal.
* `check_cmd`: Define a custom shell command to count updates.
* `upgrade_cmd`: Define the command to perform the actual upgrade.

> [!TIP]
> For a full list of variables and examples for custom distros, visit our [Full Configuration Guide](https://github.com/YOUR_USERNAME/YOUR_REPO/wiki/Configuration-Guide).

**Available Settings:**
* **Update Command:** The command used to check for updates (e.g., `apt list --upgradable`).
* **Update Manager:** The application launched to actually perform the upgrade.
* **Check Interval:** How often the script should run in the background (if managed by a daemon).
* **Terminal Emulator:** The terminal used if your update manager is a CLI tool.

## 📝 License & Credits
* **Author:** purpleleaf
* **Credits:** Part of the PMT2e suite, inspired by the nwg-piotr T2EC project.
* **License:** GPL-3.0