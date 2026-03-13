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