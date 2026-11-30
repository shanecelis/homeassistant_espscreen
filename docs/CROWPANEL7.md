# Elecrow CrowPanel 7.0 inch HMI, experimental

This is the **Elecrow CrowPanel 7.0-inch HMI ESP32 display**: an 800 x 480 panel over RGB, GT911 capacitive touch, and
an ESP32-S3-WROOM-1-N4R8 with 4 MB of flash and 8 MB of octal PSRAM. The display drivers are the EK9716BD3 and the
EK73002. It is not the [CrowPanel Advanced 10.1-inch](CROWPANEL101.md), which is an ESP32-P4.

The pins come from Elecrow's examples for hardware V1.0 and V2.0. Their ESPHome lesson leaves the porches out, and that
driver's defaults do not sync this panel: the backlight comes on and the glass stays black. The timings here are the
ones their Arduino uses to draw on this glass, 15 MHz and the wider sync pulses below. The picture has not been
confirmed on a board here yet.

## Which board

**Hardware revisions V1.0 and V2.0.** The revision is printed on the board. V3 is a different board: it adds a PCA9557
on the touch reset, and this firmware is not for it. V2 added automatic download over USB. A V1 board may need the
BOOT button held while flashing.

## Install

Update Tessera Screen Manager and choose **CrowPanel · 7 inch** (7.0 HMI ESP32-S3, marked Experimental) in
**New screen**. Follow [Easy setup](EASY_SETUP.md) to create a profile with its own name, Wi-Fi references and unique
API/OTA keys. Choose the correct USB port, or download the firmware to flash with ESPHome Web from your own computer.
Keep an existing working profile if the board is already installed. Tessera adds it to Home Assistant by itself once it
is on your Wi-Fi; then add its tiles.

The remote package is `packages/crowpanel7.yaml` and the checkout entry `checkout/crowpanel7.yaml`. Each combines
`packages/core.yaml` with the board file `packages/boards/crowpanel7.yaml`.

The one USB port goes through a USB-to-UART chip. GPIO19 and GPIO20 are the touch bus, so they are not the chip's USB.
The logs go out over the UART.

This board has 4 MB of flash, so it uses the wide partition table the CYD and the Hosyond use
([FLASH_LAYOUT.md](FLASH_LAYOUT.md), [UPDATING_4MB_SCREENS.md](UPDATING_4MB_SCREENS.md)). The first install over USB
writes that table with the firmware. It builds with ESPHome 2026.9.0 or newer, which is what Tessera Screen Manager
ships.

## Layout and capabilities

- 800 x 480 at 133 dpi, the compact look. The standard look's fonts do not fit 4 MB of flash: a build of them, with
  camera pictures, was 2,343,904 bytes, and the slot holds 2,031,616. A screen starts with four columns of four lying
  down and two columns of seven standing up, the same count as the other 7-inch 800 x 480 boards. The letters are the
  compact look's. The editor's Grid button gives it another.
- The panel is 800 x 480 itself, so it lies down without a turn.
- The backlight is a PWM pin (GPIO2, 1220 Hz): brightness is a percentage, and standby, night mode, Sleep, Wake and
  the alert's flashes are enabled. There is no separate wake button. GPIO0 is the pixel clock, and it is also the
  BOOT button, so a press is not read as a key. Touch wakes the screen.
- 4 MB of flash puts the screen on the lite tier ([MODULES.md](MODULES.md)). It has no sections, no to-do card, no
  text editing and no light presets. The editor follows the screen.
- The bedside clock uses the display digits. Those digits are 64 px. The size this glass would otherwise take, 162 px,
  is about 43 KB, and that image was 97.7 % of the slot. At 64 px the image is 1,947,507 bytes, 95.9 % of the
  2,031,616-byte slot (ESPHome 2026.9.0). Digits a page tall would cost still more.
- No camera pictures and no full-screen snapshot. The slot cannot hold them with the rest of the firmware. The board
  has no camera of its own.
- Eight megabytes of PSRAM, so a screen can hold 128 tiles on 24 pages, as far as its memory budget allows
  ([TILE_MEMORY.md](TILE_MEMORY.md)).
- The GT911 reports pixel coordinates, with no calibration. Elecrow's V1/V2 Arduino maps both axes backwards, and
  their ESPHome example does not configure touch. This file mirrors both axes. It has not been checked on the glass.
- LVGL uses a 12 % draw buffer, as the other 800 x 480 boards do.

## Hardware references

- [Elecrow's repository for this board](https://github.com/Elecrow-RD/CrowPanel-7.0-HMI-ESP32-Display-800x480),
  hardware V1.0 and V2.0: `example/V1.0_and_V2.0/Esphome/7.0-ESPHome.yaml` for the display, and
  `example/V1.0_and_V2.0/Arduino/arduino_code/example_code/touch.h` for the touch axes. Not the V3 examples.
- [ESPHome MIPI RGB](https://esphome.io/components/display/mipi_rgb/). ESPHome has no model for this panel, so it is
  the generic `RPI` model with this board's pins.
- The pins:
  - I2C: SDA GPIO19, SCL GPIO20, at 50 kHz. Those pins are also the chip's USB pins. The USB D+ pull-up stays on
    GPIO20 unless it is cleared before the bus starts, and then nothing on the bus acknowledges
    (esphome/esphome#15356). V1 and V2 leave reset and interrupt unconnected and the driver polls. Once the bus is up
    the firmware says which of 0x18, 0x5D and 0x14 answer. If a PCA9557 answers at 0x18, the board is the V3
    revision and the controller is held in reset until that chip releases it, so the firmware runs Elecrow's reset
    before the driver starts.
  - Display: DE GPIO41, HSYNC GPIO39, VSYNC GPIO40, PCLK GPIO0 at 15 MHz, inverted. Colours not inverted. Horizontal
    pulse 48, back porch 40, front porch 40. Vertical pulse 31, back porch 13, front porch 1. These are the timings
    in Elecrow's V1/V2 Arduino. Red GPIO14, 21, 47, 48, 45. Green GPIO9, 46, 3, 8, 16, 1. Blue GPIO15, 7, 6, 5, 4.
  - Backlight: GPIO2, PWM at 1220 Hz.
- The UART headers, the spare GPIO header, the battery connector and the microSD socket are not configured. The
  temperature sensor in Elecrow's lessons is a Crowbits module on the I2C header, not part of the board.

## What to report while testing

1. The board's hardware revision, a successful boot and appearance in Tessera.
2. Correct colours and a stable picture across several page changes, a restart from the screen's settings, an update
   over the air and a cold start. A picture that drifts sideways, flickers or has shifted colours points at the
   display block and its pixel clock. Swapped blue bits (a picture that is the right shape with the wrong blues)
   point at the data pins.
3. Physical taps near each corner, slider drags and edge swipes, lying down and standing up. Touch that lands mirrored
   or swapped points at the touch transform (`TOUCH_MIRROR_X`, `TOUCH_MIRROR_Y`, `TOUCH_SWAP_XY`).
4. The picture standing up as well, built that way from New screen.
5. The brightness setting across its range, standby after the timeout and the wake by touch, several times in a row,
   and night mode. Report any restart, a dark screen that does not wake, or lost touch after a wake.
6. `sensor.<screen>_heap_free` with a full layout, any reset, Wi-Fi drop or I2C error, and how long the screen stayed
   running. Under 40 KB free inside the chip is too little (docs/ADDING_A_BOARD.md).

Do not publish Wi-Fi passwords or API/OTA keys with logs.
