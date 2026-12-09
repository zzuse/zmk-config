# Experiment history: dongle stops responding, needs a hard reset

**Report:** sometimes the dongle "can't wake up" and needs a hard reboot.

> **Status (2026-12-08): fixed.** Cause: a Bluetooth controller assert (see *Captured fault: 2026-11-03*).
> Fix: `CONFIG_BT_CTLR_ADVANCED_FEATURES=y` + `CONFIG_BT_CTLR_ASSERT_OVERHEAD_START=n` in
> [`config/sofle_dongle.conf`](../config/sofle_dongle.conf). No freeze since flashing it.
**Hardware:** nice!nano v2 dongle with a 1.3" SH1106, port `0x08344000`
(behind a hub on an ASMedia xHCI controller).

**Build setup:** the `build_dongle*` dirs below live in a separate local west workspace, built with
`-DZMK_CONFIG=<this repo>/config`.
Building needs the venv on `PATH` (`~/zephyrproject/.venv/bin`), or nanopb fails with
`No module named 'google'`.

## Captured failure: 2026-10-31 (macOS unified log)

| Time | Event |
|---|---|
| 10:02:57 | Mac boots. No sleep recorded until after the failure |
| 11:22:21.7 | Screensaver idle timer (120 s) locks the screen, with no user action. A control request to the dongle goes out at about this moment |
| 11:22:26.8 | **EP0 timeout** (`0xe00002d6`) on the dongle |
| 11:23:16 | Reset or replug: `hardware connection lost`. Enumerates again 4 s later |
| 11:24:13 | Connection lost again, enumerates at 11:24:38. Cause not known: no EP0 timeout this time |

## What this shows

- **The firmware was not servicing USB.** EP0 is handled in software, and the bus showed no errors
  until the reset. That fits a halted chip whose USB hardware is still attached, or a stuck USB thread.
- **Not the Mac sleeping.** It never slept. USB selective suspend while awake is not ruled out.
- **Probably not a long idle.** Something was active about 2 min earlier (could be the mouse), and the
  dongle doesn't sleep (`ZMK_SLEEP=n`). Its OLED blanks after 20 min.
- **Any fault freezes everything.** `k_sys_fatal_error_handler` in `build_dongle/zephyr/zmk.elf` is
  Zephyr's weak default, which goes straight to `arch_system_halt`. `LOG=n` means no trace is left.
- Whether the dongle was already dead, or the request itself killed it, can't be told from these logs.
  **The root cause is not known yet.**

## Latent bugs found while reading the code (not the cause of this event)

Both leave the USB stack answering EP0, so neither explains the timeout above, but each could cause a
"keyboard dead until reset" of its own. Neither is fixed.

- `zmk/app/src/usb.c`: `is_configured` is cleared by any status mapping to `POWERED`, which includes
  `USB_DC_INTERFACE` and `USB_DC_SET_HALT`, but only `USB_DC_CONFIGURED` sets it again. After those
  events `zmk_usb_is_hid_ready()` stays false until the next bus reset.
- `zmk/app/src/split/bluetooth/central.c`: `start_scanning()` sets `is_scanning = true` before
  `bt_le_scan_start()` and doesn't clear it on failure. One failed start blocks all later scans,
  so a half that drops could never reconnect.

## Change: `CONFIG_ZMK_DONGLE_DISPLAY_GUARD` (zmk-nice-oled-zz `1ba2e24`, default n, enabled in `config/sofle_dongle.conf`)

Recovers without a hard reset and leaves evidence (`dongle_display/dongle_guard.c`). This is
a mitigation that also captures the cause, not a root-cause fix.

| OLED | Meaning | First line |
|---|---|---|
| `F` | Fatal error | `F<K_ERR reason> x<count> <uptime>m` |
| `H` | Work queue silent for 6 s | `H<queue: 0 system, 1 display, 2 USB> x<count> <uptime>m` |
| `WATCHDOG` | Nothing could run for 10 s | |
| `CPU LOCKUP` | Fault inside the fault handler | |

For `F` and `H`: line 2 is the thread, line 3 is `pc lr`, and the rest are code addresses from the stack.
Decode them against the ELF of the firmware that is on the dongle (for CI builds, rebuild the same commit locally):
`ELF=build/dongle/zephyr/zmk.elf zmk-nice-oled-zz/debug/decode.sh 0x...` (from the workspace root)
(see zmk-nice-oled-zz [`debug/README.md`](https://github.com/zzuse/zmk-nice-oled-zz/blob/main/debug/README.md))
(prefix each address with `0x`).

## Experiments

| # | Date | Build | Change | Result on hardware | Conclusion |
|---|---|---|---|---|---|
| 1 | 10-31 | `build_dongle_guard_selftest` | guard + self-test | Not known whether it was run | Should show 3 reboots, then `WATCHDOG` |
| 2 | 10-31 | `build_dongle_guard` | guard only | Ran ~3.4 days, then caught a fault and recovered by itself (see below) | **Guard works**: fault captured, record survived the reboot, OLED showed it |
| 3 | 11-04 | `build_dongle_fix` | guard + `BT_CTLR_ADVANCED_FEATURES=y`, `BT_CTLR_ASSERT_OVERHEAD_START=n` (now in `config/sofle_dongle.conf`) | **No freeze since flashing (confirmed 12-08)** | **Fix works.** Build check: `.config` differs from #2 only by these two (plus newly visible symbols that stay `n`); the assert string is gone from the ELF |

## Captured fault: 2026-11-03 (guard firmware, #2)

OLED: `F3 x1 4938m`, line 2 blank, `029d96 029d87`, trace all zeros.

- **Reason 3** is `K_ERR_KERNEL_OOPS`: a Bluetooth controller assertion (`BT_ASSERT_DIE` is `k_oops`).
- **pc `0x29d96`** is the instruction after `svc 2` in `prepare_cb`, `lll_peripheral.c:342`, which is
  `LL_ASSERT_OVERHEAD(overhead)`; **lr `0x29d87`** is the return from `assert_print` just before it.
- So the open-source controller found a **peripheral-role** radio event starting late
  (`lll_preempt_calc` returned overhead) and, because `CONFIG_BT_CTLR_ASSERT_OVERHEAD_START=y`
  (Zephyr default), crashed instead of skipping that event.
- Peripheral role means a BLE link from the dongle to a **host**. The Mac has `Sofle_RGB`
  connected over Bluetooth while the dongle is also on USB, so the dongle runs two
  central links (halves) and one peripheral link (Mac) at once.
- **Trigger, from the macOS log:** 23:25:19 the Mac did a userspace reboot; 23:25:34.8 transaction
  errors on the dongle's endpoints; 23:25:34.9 `hardware connection lost`; 23:25:35.9 enumerated again
  (the guard's reboot). The Mac's Bluetooth stack restarting and reconnecting is the likely trigger.
- **The 10-31 freeze is very likely the same bug**: under Zephyr's default handler this assert halts
  the chip, which matches the EP0 timeout, and it also happened at a Mac state change (screen lock).
  Not proven.
- Oddity in the guard: line 2 should read `ISR <thread>` for an assert in the radio ISR, but it was
  blank (`in_isr` 0, empty thread name). pc and lr match the assert exactly, so the diagnosis stands.

Zephyr's help for the option: disabling it "permits the Controller to gracefully skip radio events
that are delayed due to CPU usage latencies". Setting it alone does nothing: it sits in the
"Advanced features" menu (`visible if BT_CTLR_ADVANCED_FEATURES`), so Kconfig ignores the assignment
and warns `was assigned the value 'n' but got the value 'y'`.
