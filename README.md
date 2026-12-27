# ESP32-S3 Nightstand Wood Stove Monitor (ESPHome + LVGL)

![Round ESP32 monitor reading 500° on a miniature stove stand, with a wood fire in the background](images/remote-woodstove-monitor.jpg)

A sleek, bedside wood stove temperature & burn-stage monitor built with **ESPHome + LVGL** for the **Waveshare ESP32-S3-Touch-LCD-1.46** (412×412 round capacitive touch display + onboard speaker).

It subscribes to **any existing wood stove temperature sensor in Home Assistant** (internal flue thermocouple, stove-top surface sensor, or catalytic probe) and lets you tune all burn zones, display scaling, and audible/visual alerts live from Home Assistant — no reflashing required.

> [!WARNING]
> **Safety Notice:** This project is a convenience and burn-efficiency monitor only. It is **not** a certified life-safety device and does not replace attentive stove operation or working smoke and carbon monoxide detectors.

---

## Features
- **Real-Time Procedural Flame View**: Live curling wood-fire animation + breathing coal bed + rising ember sparks whose intensity and height scale automatically across your stove's `Cold → Overfire` range.
- **Glow Dial View**: Clean 270° color-coded perimeter halo, large high-contrast temperature readout, rate-of-change trend (`RISING`, `STEADY`, `COOLING`), and burn-cycle peak tracker.
- **3-Hour Thermal Burn Curve**: 24 color-coded history bars (7.5-minute buckets), cycle peak, current rate, and probe freshness watchdog (`OFFLINE` alert if the sensor stops reporting).
- **Smart Auto-Clearing Alerts (Visual + Onboard Speaker)**:
  - **`OVERFIRE!`**: Pulsing crimson ring + repeating urgent triple-ding when temperature hits your overfire threshold (with hysteresis so it doesn't chatter; auto-clears once cooled).
  - **`AIR OPEN?`**: Automatic runaway-climb alert when temp is high **and** climbing fast — catches accidentally leaving the air damper wide open (can be disabled or set to visual-only in HA).
  - **`TURN DOWN AIR` (Air Watch)**: Optional one-tap reload reminder that chimes when the stove hits your target turn-down temp, then auto-disarms when snoozed.
- **Nightstand-Friendly Ergonomics**:
  - **Night Ember Mode**: Dims backlight to a warm low glow (or `0%` screen-off) with tap-to-wake; active alerts always override Night Ember Mode to wake the display.
  - **Clutter-Free UI + Tactile Hardware Buttons**: No tiny buttons cluttering the round glass — tap anywhere for a large 2×2 tile menu, press the **Side `PWR` button (`GPIO6`)** to cycle views, or press **`BOOT` (`GPIO0`)** for Controls (either button snoozes an active alert blindly in the dark).
- **°F and °C Friendly**: All dial ranges, 3-hour curve bars, and flame scaling adapt dynamically to your configured `Cold → Overfire` thresholds.

---

## Hardware Required
- **Display Board**: [Waveshare ESP32-S3-Touch-LCD-1.46](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.46) (412×412 round QSPI IPS, SPD2010 display/touch, PCM5101 speaker, 16 MB Flash, 8 MB PSRAM) + USB-C power cable.
- **Stove Sensor**: Any wood stove temperature sensor already reporting to Home Assistant (for example, an ESP8266/ESP32 + MAX6675 K-type thermocouple probe).

---

## Project Files
- [ESP32 case](3d_files/esp32_case/) — Print the V2 dial housing and one each of the PWR and BOOT buttons. The STEP file contains the housing.
- [Wood stove stand](3d_files/woodstove_stand/) — Use the Heritage 3MF for all 11 pieces, or print the individual STLs with four legs, two side stones and one of each remaining part. The STEP file shows the assembly.
- `woodstove_nightstand.yaml` — Complete, self-contained ESPHome firmware for the Waveshare 1.46" display.
- `ha_night_ember_automation.yaml` — Ready-to-paste Home Assistant automation for automatic sunset/sunrise (or bedroom-light) Night Ember dimming.
- `woodstove_probe.example.yaml` — Optional example ESPHome config for building a companion ESP8266 + MAX6675 K-type thermocouple flue probe.

---

## Quick Start (ESPHome Builder in Home Assistant)

1. **Requirement**: **ESPHome 2026.10 or newer** (required for native `spd2010` touchscreen support).
2. **Create the device in ESPHome Builder**:
   - Open **ESPHome Builder** → **+ New Device** → name it `woodstove-nightstand`, select **ESP32-S3**, then click **Skip** on install.
   - Click **Edit** and paste `woodstove_nightstand.yaml`.
3. **Configure the `substitutions:` block at the very top of `woodstove_nightstand.yaml`**:
   - Set `stove_temp_entity` to your Home Assistant wood stove temperature sensor entity ID (find it in **Developer Tools → States**).
   - Set `temp_unit` to `"°F"` or `"°C"` and optionally adjust the `default_*` starting thresholds (all thresholds can also be adjusted live in Home Assistant later).
   - Confirm `wifi_ssid` and `wifi_password` exist in ESPHome Builder's **Secrets**.
4. **First-Time USB-C Flash**:
   - Click **Install** → **Plug into this computer** (Chrome/Edge) or download Modern format and flash via [web.esphome.io](https://web.esphome.io/).
   - *Tip:* If it doesn't enter flash mode automatically, hold **BOOT** while plugging in USB-C, then release. All future updates flash wirelessly over Wi-Fi (OTA).
5. **Adopt in Home Assistant**:
   - Go to **Settings → Devices & Services** and adopt **Wood Stove Monitor**.

---

## Suggested Starting Presets *(Tune Live in HA's Configuration Card)*

Every stove and probe placement reads differently — adjust these live under the device's **Configuration** card in Home Assistant:

| Probe Type | Cold | Cruise Min | Hot Stage | Overfire Alert | Air Open Min | Air Open Climb Rate | Air Watch Target |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Internal Flue Probe (°F)** *(Default)* | `150` | `350` | `750` | `900` | `650` | `15 °F/m` | `700` |
| **Stove-Top Surface Probe (°F)** | `120` | `250` | `550` | `650` | `450` | `10 °F/m` | `500` |
| **Internal Flue Probe (°C)** | `65` | `175` | `400` | `480` | `340` | `8 °C/m` | `370` |

---

## Controls & Home Assistant Entities

### On-Device Navigation
- **Physical `PWR` Button (`GPIO6`)**: Cycles **`Flame View → Glow Dial → 3-Hr Curve → Flame View`** (or **Snoozes** active alert).
- **Physical `BOOT` Button (`GPIO0`)**: Toggles **Controls** page (or **Snoozes** active alert).
- **Touchscreen**: Tap anywhere on Flame View or Glow Dial to open the 2×2 tile menu (`FLAME`, `DIAL`, `CURVE`, `CTRL`); auto-hides after 6 seconds. *(When dimmed in Night Ember Mode, the first tap only wakes the screen.)*

### Home Assistant Entities
- **Controls**: `Display Backlight`, `Night Ember Mode`, `Air Watch Mode`, `Mute Speaker`, `Snooze Alerts`, `Test Ding Chime`, `Default Home Screen` (`Glow Dial` / `Flame View`), `Flame Demo Mode`, `Flame Demo Temp`.
- **Configuration** *(persisted in flash)*: `Overfire Alert Temp`, `Overfire Ding Interval`, `Air Open Alert Enabled`, `Air Open Alert Sound`, `Air Open Min Temp`, `Air Open Climb Rate`, `Air Watch Target Temp`, `Cold Stove Temp`, `Cruise Min Temp`, `Hot Stage Temp`, `Snooze Duration`, `Night Ember Brightness`, `Day Brightness`, `Color Palette` (`Warm Ember` / `Heat Spectrum`).
- **Sensors / Binary Sensors** *(great for optional phone push alerts)*: `Stove Rate of Change`, `Stove Cycle Peak`, `Stove Burn Stage`, `Overfire Alert`, `Air Open Alert`, `Probe Stale Warning`.

### Automatic Night Mode
To dim automatically at sunset/bedtime (or when your bedroom light turns off), paste `ha_night_ember_automation.yaml` into **Home Assistant → Settings → Automations & Scenes → Create Automation → Edit in YAML**.

---

## Troubleshooting
- **`Platform not found: 'touchscreen.spd2010'`**: Update **ESPHome Device Builder** to **2026.10 or newer** and refresh your browser tab.
- **Screen stuck on `WAITING`**: Confirm the device is adopted under **Settings → Devices & Services → ESPHome** and verify `stove_temp_entity` matches your sensor's exact entity ID in **Developer Tools → States**.
- **Speaker too loud or too quiet**: Adjust `speaker_gain` in `substitutions:` (e.g., `"35%"` to `"85%"`).
- **Display or touch doesn't respond on a different board revision**: Check ESPHome logs for the I²C scan (`0x20` for PCA9554 and `0x53` for SPD2010) and verify `reset_pin: number:` under `display:` (`1`) and `touchscreen:` (`0`).
