# Acer Nitro AN16-42 — Keyboard Fixes (udev hwdb)

Fixes four firmware-level keyboard quirks on the **Acer Nitro AN16-42** using udev hwdb rules. No kernel module or driver patching required — works with the stock `acer_wmi` driver on any Linux distribution.

## What it fixes

| Key | Problem | Fix |
|-----|---------|-----|
| **FN+F8** (mic mute) | Fires `KEY_F15` instead of `KEY_MICMUTE` | Remapped to `KEY_MICMUTE` — KDE and PipeWire handle it natively |
| **FN+F10** (touchpad toggle) | Always fires `KEY_TOUCHPAD_OFF` regardless of touchpad state | Remapped to `KEY_TOUCHPAD_TOGGLE` so it works bidirectionally |
| **FN+F12** (KB backlight up) | Fires a spurious side-effect keycode on the AT keyboard | Suppressed |
| **FN+F6** (screen brightness up) | Fires a redundant duplicate keycode via WMI | Suppressed |

## Requirements

- Linux kernel with `acer_wmi` module (standard on any distro for Acer hardware)
- `systemd` (for `systemd-hwdb`)

No reboot required after installation.

## Installation

```bash
sudo cp 90-acer-nitro-an16-42.hwdb /etc/udev/hwdb.d/
sudo systemd-hwdb update
sudo udevadm trigger
```

Changes take effect immediately — no reboot needed.

## Uninstallation

```bash
sudo rm /etc/udev/hwdb.d/90-acer-nitro-an16-42.hwdb
sudo systemd-hwdb update
sudo udevadm trigger
```

All keys revert to their default firmware behavior instantly.

## Notes

### Nitro Sense button

The Nitro Sense button already fires `KEY_PRESENTATION` correctly with the stock driver — no fix needed. To bind it to an action, add it as a custom shortcut in your desktop environment (KDE: **System Settings → Shortcuts → Custom Shortcuts**).

### How udev hwdb works

hwdb rules intercept the raw scan codes that the firmware sends before they reach the desktop. The rules here are scoped to the Acer Nitro AN16-42 by DMI match (AT keyboard rules) and by device bus/vendor/product ID (WMI rules), so they do not affect any other hardware.

### Tested on

- Acer Nitro AN16-42
- CachyOS (Arch Linux), kernel 6.19, `acer_wmi` driver
