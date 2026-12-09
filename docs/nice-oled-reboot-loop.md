# Experiment history: nice_oled reboot loop

**Report** (user of `zzuse/zmk-nice-oled-zz`): Sofle + `nice_oled` on `zmkfirmware/zmk@main`
with `CONFIG_ZMK_POINTING=y` reboots every ~2 s.
**Repro config:** https://github.com/DLBPointon/zmk-config at `0a14798`.
**Hardware:** your own Sofle left half (nice!nano v2, SSD1306 128x32), running as the BLE **central**.

**Pinned revisions** (`west.lock.txt`): zmk `4dd95d78` (main) · zmk-nice-oled-zz `a43f1eb` ·
zephyr `10ba6d0` (v4.1.0+zmk-fixes) · LVGL `f1db87e` (9.3.0) · Zephyr SDK 0.17.0.

## Root cause

The display work-queue thread peaks at **3168 B** of stack on the central screen (`widgets/screen.c`),
above ZMK's default `CONFIG_ZMK_DISPLAY_DEDICATED_THREAD_STACK_SIZE=3072`. The overflow corrupts the
neighbouring stack (`lowprio_q_stack`), and the firmware crashes ~1.2 s after boot.
`nice_oled/fatal.c` (`NICE_OLED_REBOOT_ON_FATAL=y`, added in `a43f1eb`) then rebooted
immediately, which turned the crash into a silent reboot loop and discarded the fault log.

## Experiments

Build dirs are under `build/` of a separate repro workspace. Some were rebuilt later with newer debug code, so a dir's current
contents may differ from the run recorded here.

| # | Date | Build | Change vs. user config | Result on hardware | Conclusion |
|---|---|---|---|---|---|
| 0 | 10-22 | (none) | user HEAD `dc892aa` | **Does not build**: `NICE_OLED_GEM_ANIMATION=n` (missing `CONFIG_`) → Kconfig warning → abort | User's latest commit is broken; repro at `0a14798` |
| 1 | 10-22 | `left` | none | Reboots every ~2 s. FLASH 46.5 %, RAM 28.7 % | Reproduced on your board; not a static memory problem |
| 2 | 10-22 | `left-nopointing` | `CONFIG_ZMK_POINTING=n` | Still reboots every ~2 s | **Pointing ruled out** |
| 3 | 10-22 | `left-debug` (v1) | `zmk-usb-logging` snippet, `NICE_OLED_REBOOT_ON_FATAL=n`, `fault-capture` module, thread analyzer | `FAULT x1: reason 25` (`K_ERR_ARM_BUS_PRECISE_DATA_BUS`); pc = `clear_bit` (`lv_draw_sw_blend_to_i1.c:1109`), lr = `lv_draw_sw_blend_image_to_i1` | LVGL 1-bit blend wrote through a bad pointer. A symptom, not the cause |
| 4 | 10-22 | `left-debug` (v2) | #3 + `EXTRA_EXCEPTION_INFO`, registers/PSP/backtrace capture | `reason 35` (illegal EPSR, `pc=0`); `psp=0x2000ecf0` is **80 B below** `display_work_stack_area` (`0x2000ed40`, `0xc00`); thread fields = `0xaaaaaaaa` fill. Analyzer: `display queue 3072 / 3072 (100 %)` | **Display thread stack overflow** |
| 5 | 10-22 | `left-fix` | `DISPLAY_DEDICATED_THREAD_STACK_SIZE=5120` only | Stable 10 min, no reboot | **Fix confirmed** |
| 6 | 10-22 | `left-debug-6k` (first) | debug + 6144 + `HW_STACK_PROTECTION=y` | Didn't start | Suspected an overflow during boot. Later shown to be a fluke (#9) |
| 7 | 10-22 | `left-debug-6k` | debug + 6144, guard off | `display queue 3168 / 6144 (51 %)`; all other threads ≤ 67 % | **Peak measured: 3168 B** (96 B over 3072) |
| 8 | 10-22 | `left-debug-6k-guard-main2k` | #6 + `MAIN_STACK_SIZE=2048` | Boots; display 3168; `main stack: usage 696 / 2048` | `main` uses far less than 1024; the "main overflow" theory was wrong |
| 9 | 10-23 | `left-debug-6k-guard-main1k` | #6 rebuilt (`.config` differs from #8 only in `MAIN_STACK_SIZE`) | Boots; `main 696 / 1024 (67 %)`; no fault | #6 was a fluke; no boot-time overflow anywhere |
| 10 | 10-23 | `left-debug-4k` | debug + 4096 + guard; exercised 4 modifiers, layers, USB plug, BT | `display queue 3168 / 4096 (77 %)`, no fault after 90 s; `main 760 / 1024` | **4096 is safe** (928 B headroom) and chosen as the module default |
| 11 | 10-23 | `left-module-fix`, `right-module-fix` | none: module patched (see below), user config as-is | Build only: display stack `0x1000` (4096), `NICE_OLED_REBOOT_ON_FATAL` off, Zephyr's weak fatal handler linked. **Not yet run on hardware** | Module change verified at build level |

### Dead ends and lessons

- **Kconfig default didn't apply** (first attempt at #11): `config ZMK_DISPLAY_DEDICATED_THREAD_STACK_SIZE`
  / `default 4096` in `nice_oled/Kconfig.defconfig` still produced 3072. ZMK's `app/Kconfig` defines the
  symbol (with `default 3072`) at line 287, before it sources shield `Kconfig.defconfig` files
  (line 716+). In Kconfig the first matching default wins. The fix was to set it in `nice_oled.conf`,
  the same way ZMK's `nice_view.conf` and this module's `dongle_display.conf` do.
- **USB logging on ZMK main** needs the `zmk-usb-logging` snippet (`-S zmk-usb-logging`).
  `-DCONFIG_ZMK_USB_LOGGING=y` alone fails Kconfig (no CDC-ACM devicetree node).
- **Reboot-on-fatal hides crashes**: Zephyr logs the fault in deferred mode, and rebooting inside
  `k_sys_fatal_error_handler` discards it. Returning from the handler (Zephyr then aborts only the
  faulting thread) let the log reach USB.
- **Single runs mislead**: #6 led to a wrong "main overflows" conclusion until #8/#9 measured it.
- Why your own setup never hit it: your `sofle.conf` sets the display stack to 4096, and in
  your dongle setup the halves are peripherals running the lighter `screen_peripheral.c`.
- ZMK display code, LVGL and Zephyr are identical between your older ZMK `9490391` and `main`,
  so the ZMK version was not a factor.

## Module change (`zmk-nice-oled-zz`, released in commit `fa8cf87`)

- `boards/shields/nice_oled/nice_oled.conf`: `CONFIG_ZMK_DISPLAY_DEDICATED_THREAD_STACK_SIZE=4096`
- `boards/shields/nice_oled/Kconfig.defconfig`: `NICE_OLED_REBOOT_ON_FATAL` `default n` (+ help text)
- `README.md`: config table updated for both

## User-side workaround (for module versions before `fa8cf87`)

```conf
CONFIG_ZMK_DISPLAY_DEDICATED_THREAD_STACK_SIZE=4096
CONFIG_NICE_OLED_GEM_ANIMATION=n   # was missing the CONFIG_ prefix
```
