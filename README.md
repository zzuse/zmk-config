# Sofle RGB — ZMK Config

ZMK firmware configuration for a wireless Sofle RGB split keyboard on nice!nano v2 controllers, with
128x32 OLEDs on both halves driven by [zmk-nice-oled-zz](https://github.com/zzuse/zmk-nice-oled-zz),
and an optional nice!nano v2 dongle with a 1.3" 128x64 SH1106 OLED.

<!-- TODO: add overview photo -->
<p align="center">
  <img src="./images/overview.jpg" alt="Sofle RGB with OLEDs and dongle" width="720">
</p>

## Hardware
| Part | Details |
|---|---|
| Keyboard | Sofle RGB (split, encoders, RGB underglow) |
| Controllers | nice!nano v2 (nRF52840) ×2, plus ×1 for the dongle |
| Half displays | 0.91" 128x32 SSD1306 OLED |
| Dongle display | 1.3" 128x64 SH1106 OLED on I2C (400 kHz), rotated 180° |

## Two Ways to Run

| | Standalone | Dongle |
|---|---|---|
| Central | left half | dongle (USB powered) |
| Left half firmware | `standalone-sofle_left` | `dongle-sofle_left` (peripheral, crystal animation) |
| Right half firmware | `sofle_right` | same |
| Dongle firmware | — | `dongle-sofle_dongle` |
| Keycode / layer / modifiers shown on | left OLED | dongle OLED |
| ZMK Studio | left half | dongle |

Only the central sees keycodes, layers and modifiers, so in dongle mode those widgets move to the dongle and
both halves show the peripheral screen (battery + animation). The dongle also saves battery on the halves.

## Getting Firmware (GitHub Actions)
Every push builds all targets in [`build.yaml`](./build.yaml); pushing a `v*` tag also publishes a release.

| Artifact | Flash to | Setup |
|---|---|---|
| `standalone-sofle_left` | left half | Standalone |
| `dongle-sofle_dongle` | dongle | Dongle |
| `dongle-sofle_left` | left half | Dongle |
| `sofle_right` | right half | both |
| `settings_reset` | any | both |

### Flashing
1. Double-tap reset on the nice!nano; it mounts as a USB drive.
2. Copy the `.uf2` onto it; it reboots on its own.
3. **When switching between standalone and dongle**, flash `settings_reset` to every device first, then the
   new firmware, so the old BLE pairings are cleared. Also remove the keyboard from the host's Bluetooth list.

## Repository Layout
```
build.yaml                           CI build matrix
config/
├── west.yml                         pulls ZMK and zmk-nice-oled-zz
├── sofle.keymap                     keymap (edit this, or use ZMK Studio)
├── sofle.conf                       user settings for the halves
├── sofle_dongle.conf                user settings for the dongle
├── local_macros.dtsi.example        template for private macros (copy to local_macros.dtsi, gitignored)
└── boards/shields/sofle/            Sofle shield copy with the dongle added
    ├── sofle.dtsi, sofle-layouts.dtsi
    ├── sofle_left.overlay, sofle_right.overlay, sofle_dongle.overlay
    └── Kconfig.shield, Kconfig.defconfig, sofle*.conf
docs/                                investigation notes (dongle freeze fix, ZMK 0.4 migration, ...)
```

### Which configuration wins
Kconfig files are applied in order, and the **last** value wins:
1. `config/boards/shields/sofle/sofle.conf` and `sofle_left.conf` / `sofle_right.conf` — shield defaults
2. `config/sofle.conf` or `config/sofle_dongle.conf` — user overrides
3. `cmake-args` in `build.yaml` (or `-D...` on the command line) — per-build overrides, e.g. the dongle-mode
   left half gets `-DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=n -DCONFIG_NICE_OLED_PERIPHERAL_CRYSTAL=y`

### Dongle display tweaks
In `config/boards/shields/sofle/sofle_dongle.overlay`, `&oled`:
- Rotation: `segment-remap` and `com-invdir` are deleted to rotate 180°. Keep both for the original orientation.
- If the image is shifted 2 px sideways, change `segment-offset` between `<2>` and `<0>`.
- Delete `inversion-on` to swap black and white.

## Building Locally (macOS)
Ref: [Zephyr getting started](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
(Windows and Linux work too).

### 1. Toolchain
```sh
brew install cmake ninja gperf python3 python-tk ccache qemu dtc libmagic wget openocd
python3 -m venv ~/zephyrproject/.venv
source ~/zephyrproject/.venv/bin/activate
pip install west
```
Install the [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html) 0.17.0 (arm-zephyr-eabi).
`build.sh` looks for it in `~/Documents/Code/Self/zmk/zephyr-sdk-0.17.0`; elsewhere, set `ZEPHYR_SDK_INSTALL_DIR`.

Only `arm-zephyr-eabi` is needed: the nice!nano is an nRF52840 (ARM Cortex-M4). The local SDK was trimmed
to just that toolchain plus `cmake/`, `sdk_toolchains`, `sdk_version` and `setup.sh`, which saves several GB.
To add another toolchain later, for example for a board with a different CPU, run the SDK's own setup script.
It downloads the toolchain:
```sh
cd ~/Documents/Code/Self/zmk/zephyr-sdk-0.17.0
./setup.sh -t riscv64-zephyr-elf   # one toolchain; names are listed in sdk_toolchains
./setup.sh -t all                  # every toolchain (large)
./setup.sh -c                      # register the SDK's CMake package again, if CMake can't find it
```

### 2. Workspace
The workspace is a separate folder that **contains** this repo, so ZMK, Zephyr and the modules (about 3 GB)
stay out of it:
```
zmk-dev/                     west workspace (any name, not a git repo)
├── .west/config             tells west the manifest is zmk-config/config/west.yml
├── zmk-config/              this repo: edit, commit and push here
├── zmk-nice-oled-zz/        display module (a real git clone, also pushable)
├── zmk/  zephyr/  modules/  fetched by `west update`
└── build/<name>/            build output
```

Set it up once:
```sh
mkdir zmk-dev && cd zmk-dev
git clone https://github.com/zzuse/zmk-config zmk-config
cp zmk-config/config/local_macros.dtsi.example zmk-config/config/local_macros.dtsi   # optional, private macros

# Point west at the manifest by hand. Don't use `west init -l zmk-config/config`: it makes
# zmk-config/ the workspace and drops zmk/, zephyr/ and modules/ into this repo.
mkdir .west
cat > .west/config <<'CFG'
[manifest]
path = zmk-config/config
file = west.yml

[zephyr]
base = zephyr
CFG

west update --narrow -o=--depth=1   # shallow clones of the pinned revisions
west packages pip --install         # Zephyr's Python deps, incl. protobuf for ZMK Studio builds
```

To work on the display module, give its clone full history and a branch (once):
```sh
cd zmk-nice-oled-zz
git fetch --unshallow zzuse && git fetch zzuse '+refs/heads/*:refs/remotes/zzuse/*'
git checkout -B main zzuse/main && cd ..
```

### 3. Build
Run everything from the workspace root, with the venv active (once per terminal):
```sh
source ~/zephyrproject/.venv/bin/activate
T=zmk-nice-oled-zz/debug/build.sh
```

| Firmware | Command |
|---|---|
| Dongle (dongle mode) | `SNIPPET=studio-rpc-usb-uart BUILD_DIR=build/dongle $T dongle` |
| Left half (dongle mode) | `BUILD_DIR=build/left_peripheral $T left -DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=n -DCONFIG_NICE_OLED_PERIPHERAL_CRYSTAL=y` |
| Left half (standalone) | `SNIPPET=studio-rpc-usb-uart BUILD_DIR=build/left $T left` |
| Right half (both modes) | `BUILD_DIR=build/right $T right` |
| Settings reset | `BUILD_DIR=build/reset $T reset` |

The firmware is at `build/<name>/zephyr/zmk.uf2`. Every `build.sh` run is a clean (pristine) build. After
editing the keymap or a `.conf`, `ninja -C build/<name>` rebuilds only what changed.

`build.sh` (from [zmk-nice-oled-zz `debug/`](https://github.com/zzuse/zmk-nice-oled-zz/tree/main/debug)) wraps
`west build` the way GitHub Actions calls it. Put `DEBUG=1` in front for USB logging and crash capture (see
its README). The plain command it runs, for example for the right half:
```sh
west build -p -s zmk/app -d build/right -b nice_nano//zmk -- \
  -DZMK_CONFIG=$PWD/zmk-config/config -DZMK_EXTRA_MODULES=$PWD/zmk-config -DSHIELD="sofle_right nice_oled"
```

### Build flags
| Flag | Meaning |
|---|---|
| `-p` / `-p always` | Pristine build (same as `west build -t pristine`) |
| `-S studio-rpc-usb-uart` | Enable ZMK Studio over USB (central only); `SNIPPET=` in `build.sh` |
| `-S zmk-usb-logging` | Debug logging over USB serial; read with `tio /dev/tty.usbmodem*`; `DEBUG=1` in `build.sh` |
| `-d build/<name>` | Separate build directory per target; `BUILD_DIR=` in `build.sh` |

### 4. Keep the workspace in sync: `west update -k`
Run this from the workspace root whenever `config/west.yml` changes: after you bump a pinned commit, or after
pulling a zmk-config commit that did. Then build again.
```sh
west update -k
```
`west update` checks every project out at the commit pinned in `config/west.yml`. `-k`
(`--keep-descendants`) leaves a project alone if you have a branch checked out that is *newer* than the pin,
so commits you've made in `zmk-nice-oled-zz/` but not pinned yet aren't switched away from. Without `-k`
those commits stay on your branch, but the checkout jumps back to the pinned commit.

### Versions
- `main`: ZMK 0.4 (in development) — Zephyr 4.1, LVGL 9. ZMK and zmk-nice-oled-zz are pinned to commits in
  `config/west.yml`, so a build always uses the same code.
- Tag `v0.3`: ZMK 0.3 stable

**Updating ZMK or the module:**
1. For the module: commit and push in `zmk-nice-oled-zz/` first, because GitHub Actions fetches it from GitHub.
2. Put the new commit SHA in `config/west.yml`. For ZMK, also in `.github/workflows/build.yml`.
3. `west update -k`, build, and test on the keyboard.
4. Commit and push zmk-config.

## Build Log
<table>
  <tr>
    <td align="center"><img src="./images/1.jpg" width="120"><br>OLED</td>
    <td align="center"><img src="./images/2.jpg" width="120"><br>Encoder</td>
    <td align="center"><img src="./images/3.jpg" width="120"><br>Switches</td>
    <td align="center"><img src="./images/4.jpg" width="120"><br>LEDs</td>
  </tr>
  <tr>
    <td align="center"><img src="./images/5.jpg" width="120"><br>Battery</td>
    <td align="center"><img src="./images/6.jpg" width="120"><br>Keycaps</td>
    <td align="center"><img src="./images/7.jpg" width="120"><br>Firmware</td>
    <td></td>
  </tr>
</table>
