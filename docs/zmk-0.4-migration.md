# ZMK Zephyr 4.1 / LVGL 9 Compatibility Update

This repository has been updated to support the migration to Zephyr 4.1, which introduced breaking changes in board naming conventions and the LVGL v9 display library.

## Key Changes

### 1. ZMK Configuration (`config/`)
Updated configuration files to remove deprecated symbols now handled automatically by the new ZMK core.
- **Files**: `sofle.conf`, `boards/shields/sofle/sofle_left.conf`, `boards/shields/sofle/Kconfig.defconfig`
- **Change**: Removed `CONFIG_WS2812_STRIP=y` as it caused Kconfig type-conflict errors in the new build system.

### 2. Nice!OLED Module (`zmk-nice-oled-zz/`)
The `nice_oled` shield required a significant port to remain compatible with the LVGL 9 API overhaul.

#### Drawing Helpers (`widgets/util.c` & `widgets/util.h`)
- Implemented `canvas_draw_...` wrapper functions (line, rect, text, img) to bridge the gap between the old canvas API and the new LVGL 9 `lv_layer_t` drawing model.
- Updated `rotate_canvas` to use the new `lv_draw_sw_rotate` function.

#### Widget Logic (`widgets/`)
- **Bulk Type Updates**: Performed a global migration of types and functions:
  - `lv_img_dsc_t` → `lv_image_dsc_t`
  - `lv_draw_img_dsc_t` → `lv_draw_image_dsc_t`
  - `lv_canvas_draw_text` → `canvas_draw_text` (via helper)
  - `LV_IMG_CF_TRUE_COLOR` → `LV_COLOR_FORMAT_NATIVE`
- **Screen Logic**: Updated `screen.c` to use the renamed `zmk_endpoint_get_selected()` function and corrected struct initialization braces.

#### Assets (`assets/`)
- Updated all generated image files (`images.c`, `luna_images.c`, etc.) to match the new `lv_image_header_t` structure:
  - Replaced `always_zero` and `reserved` fields with `magic` (0x19) and `flags`.
  - Updated color formats from `LV_IMG_CF_INDEXED_1BIT` to `LV_COLOR_FORMAT_I1`.

### 3. Build Environment
- Resolved a board name conflict by temporarily renaming the duplicate `pillbug` definition in `zmk/app/module`.
- Updated the build command to use the new variant-aware board identifier: `nice_nano//zmk`.

## Build Command
The firmware was successfully built using:
```bash
export PATH="~/zephyrproject/.venv/bin:$PATH"
west build -p -s zmk/app -b nice_nano//zmk -S studio-rpc-usb-uart -- 
  -DZMK_CONFIG=$(pwd)/config 
  -DSHIELD="sofle_left nice_oled"
```
The resulting firmware is located at `build/zephyr/zmk.uf2`.
