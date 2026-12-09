# Notes

| Doc | What it covers |
|---|---|
| [dongle-freeze.md](dongle-freeze.md) | Dongle stopped responding until a hard reset: investigation, the `dongle_display` guard, and the Bluetooth controller fix (fixed) |
| [nice-oled-reboot-loop.md](nice-oled-reboot-loop.md) | A user's `nice_oled` reboot loop: display thread stack overflow, fixed in zmk-nice-oled-zz `fa8cf87` |
| [zmk-0.4-migration.md](zmk-0.4-migration.md) | What changed moving to ZMK 0.4 (Zephyr 4.1, LVGL 9), config and module side |
| [codebase-structure.md](codebase-structure.md) | Overview of how a ZMK west workspace fits together |

Build dir names mentioned in these notes (`build_dongle_fix/`, `build/left-debug/`, ...) refer to local west
workspaces, not to this repo.
