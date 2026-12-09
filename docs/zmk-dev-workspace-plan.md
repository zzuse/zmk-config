# Plan: clean dev workspace for my own config

> **Status 2026-12-09:** done except the `DEBUG=1` stack baseline in step 6. The workspace is `w/zmk-dev`, and
> this repo lives in it at `w/zmk-dev/zmk-config`. `zmk-for-keyboards` is retired (only `.archive/` is left).

Goal: a new west workspace (`~/Documents/Code/Self/zmk/w/zmk-dev`) for my own Sofle config, with
the same build/debug tooling as the repro workspace (`zmk-user-issue`), which stays as is for user reports.

## 1. Decide where my config lives (do this first)

- [x] Choose **one** config repo (done: this repo, `~/Documents/Code/Self/zmk/zmk-config`). Local builds use `~/Documents/Code/Self/zmk/zmk-config/config`, but
      `zmk-for-keyboards` (branch `temp-vertical-oled`) has the sofle shield files deleted from its
      working tree. Pick one and copy over what's missing from the other (`sofle_dongle.overlay`,
      `local_macros.dtsi`, `.conf` files).
- [x] Commit or stash the work on `temp-vertical-oled`, so nothing exists only as uncommitted changes
      (done: the old repo's git dir is in `zmk-for-keyboards/.archive/git`).
- [x] (done 2026-12-08: zmk `603bc3c7` = main 2026-12-06, module `a979714`, workflow pinned to the same zmk SHA)
      Pin `config/west.yml`: `zmk` to a commit/tag instead of `main` (e.g. `4dd95d78`, which this
      investigation tested), and the module to `fa8cf87` or a tag. Pin the workflow
      `build-user-config.yml@<ref>` the same way, so local and CI builds match.

## 2. Create the new workspace (same layout as zmk-user-issue)

- [x] `mkdir ~/Documents/Code/Self/zmk/w/zmk-dev`, then ~~clone~~ **move** the config repo into `zmk-dev/zmk-config`
      (one copy, keeps `local_macros.dtsi`; a symlink at the old path keeps old builds working).
- [x] Write `.west/config` by hand, with `path = zmk-config/config` (see README step 3). Don't run
      `west init -l`, which would put the whole workspace inside the config repo.
- [x] `west update --narrow -o=--depth=1`.

## 3. Tooling

- [x] The tools are in zmk-nice-oled-zz `debug/` (`build.sh`, `decode.sh`, `lock.sh`, `fault-capture`,
      `debug.conf`), so `west update` brings them. Only `.gitignore` needs copying from zmk-user-issue.
- [x] `debug/build.sh` targets cover my four builds:
  - `dongle` → `sofle_dongle dongle_display` + `-S studio-rpc-usb-uart`
  - `left` → `sofle_left nice_oled`
  - `right` → `sofle_right nice_oled`
  - `reset` → `settings_reset`
- [x] **Delete `CONFIG_NICE_OLED_REBOOT_ON_FATAL=n` from `debug.conf`** (done; `build.sh` passes it only when the module has it). It's the default since
      `fa8cf87`, and on the dongle build the symbol doesn't exist, so the line would fail the build.
- [x] `DEBUG=1 debug/build.sh dongle` builds (tested 2026-12-08, without Studio; it turns the guard off).
- [ ] Still untested: `SNIPPET=studio-rpc-usb-uart DEBUG=1`, which combines two USB serial snippets.

## 4. Module development without the workspace switching my branch

`west update` puts the module back on the commit pinned in the manifest. Pick one:

- **Chosen: Simple.** Work inside the workspace's `zmk-nice-oled-zz/`. It's a real git clone (commit and push
  from it). Done: it has full history and `main` tracking `zzuse/main`. Use `west update -k` (keeps commits newer than the
  pin), and bump the module SHA in `config/west.yml` after pushing a module change.
- **Cleaner:** add a `west-dev.yml` without the module, point `.west/config` at it, and have
  `build.sh` add the dev clone with `-DZMK_EXTRA_MODULES`. CI keeps using `west.yml`.
  Tradeoff: two manifests to keep in sync.

## 5. Leave the old zmk/ patches behind

- [x] `app/prj.conf` logging lines: not needed; `DEBUG=1` uses the `zmk-usb-logging` snippet.
- [x] `battery_common.c`: only a newline at end of file, so drop it.
- [x] Deleted `pillbug` board: build without deleting it. If nothing fails, forget it (nothing failed). If something
      does, write down why.

## 6. Check the new workspace matches my current firmware

- [x] Build all targets: all five from `build.yaml` build (2026-12-08), in `w/zmk-dev/build/<name>`.
- [x] `diff` the dongle `.config` against `zmk-for-keyboards/build_dongle_fix` (the halves' old builds were
      deleted). Only 16 lines differ: `CONSOLE` off (the old `prj.conf` patch had turned it on, with no output
      since `LOG=n`), `BT_DIS_PNP_VID_SRC` 1→2 (upstream switched the Device Information vendor ID to the USB
      namespace), and two new ZMK symbols. Guard, BT fix, Studio, stack size and sleep settings are identical. Expect
      differences only from the newer ZMK and the module changes.
- [x] Flash all three devices (2026-12-09; RGB toggle fixed on the way, see `sofle_dongle.conf`).
- [ ] One `DEBUG=1` build per device: note the thread analyzer baseline (display queue, main) in a
      notes file, so the next crash has something to compare against.

## 7. Clean up the old workspace (after step 6 works)

- [x] Retire `zmk-for-keyboards` (2026-12-09): everything removed except `.archive/` (old git dir, original
      notes) and a README. Also removed: `workspace.v0.3/` (same as tag/release `v0.3`), the old-path symlink,
      the solved case's builds in `zmk-user-issue/build/` (logs kept), and every SDK toolchain except
      `arm-zephyr-eabi` (re-add others with the SDK's `setup.sh -t <toolchain>`).
- [x] Keep `zmk-user-issue` for user reports.
