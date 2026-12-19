# Waveshare ESP32-S3-Touch-LCD-7B — Home Assistant Dashboard

ESPHome + LVGL touchscreen dashboard built for your **Waveshare ESP32-S3-Touch-LCD-7B** (`1024×600` 7-inch capacitive touch screen, ESP32-S3-WROOM-1-N16R8, 16 MB Flash, 8 MB Octal PSRAM, CH32V003 I/O expander, GT911 touch).

## Features

- **Swipeable 2-Tab Interface** (swipe left/right anywhere on the screen **or** tap the top tab bar):
  - **Tab 1 — Climate Control**
    - **Automation Enabled**: Live toggle switch (`switch.smart_climate_optimizer_automation_enabled`)
    - **Current HVAC Mode**: Color-coded live state from `climate.izone_controller_402001812` + recommended HVAC & fan mode subtitle
    - **Base Ideal Temp**: Interactive `-` / `+` controls (`0.5 °C` steps, `18.0–28.0 °C`) controlling `number.smart_climate_optimizer_base_ideal_temperature`, plus effective target readout
    - **Live Decision & Planned Actions**: Active strategy, `ACTIVE` / `DRY-RUN` badge, decision reason (`sensor.smart_climate_optimizer_decision_reason`), and formatted planned/executed actions (`last_actions`)
  - **Tab 2 — EV Charging**
    - **Automation Enabled**: Live toggle switch (`switch.smart_ev_charger_optimizer_automation_enabled`)
    - **Target Current**: Large amperage readout (`sensor.smart_ev_charger_optimizer_target_charging_current`) with EV SOC % and Excess Solar kW context
    - **Recommended Action**: Color-coded `START CHARGING` / `STOP CHARGING` / `HOLD` (`sensor.smart_ev_charger_optimizer_recommended_charging_action`) + active strategy
    - **Emergency Charge ON / OFF**: Dedicated **ON (1 Hour)** and **OFF (Cancel)** buttons (`button.smart_ev_charger_optimizer_emergency_charge_1h` / `button.smart_ev_charger_optimizer_cancel_emergency_charge`) with live active status & remaining timer
    - **Live EV Decision**: Decision reason and last action readout
- **Auto-Dim Backlight**: Dims to 20% after 5 minutes of inactivity and wakes to 85% on touch (also exposed as `light.esp32_home_dashboard_screen_backlight` in Home Assistant).

---

## Flashing & Setup (Recommended: ESPHome Device Builder in Home Assistant)

1. **Install/Update ESPHome**: Make sure your ESPHome Device Builder (add-on or CLI) is **version `2025.11.0` or newer** (required for the built-in `waveshare_io_ch32v003` and `mipi_rgb` components).
2. **Add Secrets**:
   - In ESPHome Dashboard, click **Secrets** (top right) and ensure `wifi_ssid`, `wifi_password`, `fallback_ap_password`, `ota_password`, and `api_encryption_key` are defined (see `secrets.yaml.example`).
   - Or if compiling locally with ESPHome CLI, copy `secrets.yaml.example` to `secrets.yaml` and fill in your values.
3. **Create the Device Config**:
   - In ESPHome Dashboard, create a new config (or copy `home-dashboard.yaml` into `/config/esphome/home-dashboard.yaml`).
4. **Flash Over USB-C (First Time)**:
   - Connect your PC/HA host to the board's **USB** Type-C port (labelled `USB`, native USB-Serial/JTAG; if not detected, hold **BOOT**, tap **RESET**, then release **BOOT** to enter download mode — note the board also has a separate `UART1` Type-C port if needed).
   - Click **Install** -> **Plug into this computer** (or run `esphome run home-dashboard.yaml` locally).
   - First compile downloads ESP-IDF + LVGL + Google Roboto fonts and takes ~3–5 minutes; subsequent OTA updates are wireless and much faster.
5. **Adopt in Home Assistant & Enable Actions (CRITICAL!)**:
   - Home Assistant will auto-discover `Home Climate & EV Dashboard` under **Settings -> Devices & Services**.
   - Click **Configure** to add it (using your `api_encryption_key`).
   - **CRITICAL STEP**: Open the device under **Settings -> Devices & Services -> ESPHome**, click **Configure** (gear icon) next to `Home Climate & EV Dashboard`, and enable:
     > **"Allow the device to perform Home Assistant actions"**
   - Without this toggle enabled, display sensors will work, but the switches, Base Ideal Temp `-`/`+` buttons, and Emergency Charge buttons will be blocked by Home Assistant.

---

## Hardware Troubleshooting Notes (Waveshare 7B)

- **Backlight brightness inverted?** On `output` (`lcd_backlight_pwm`), flip `inverted: true` to `inverted: false` if dimming behaves backwards on your hardware batch.
- **Display flicker or Wi-Fi drops?** `pclk_frequency` is set to a safe `16MHz`. You can raise it to `20MHz` or `24MHz` for higher refresh rate, or lower to `14MHz` if you ever see horizontal shifting or Wi-Fi instability.
- **No image on boot?** Double-check that your board silkscreen says **ESP32-S3-Touch-LCD-7B** (1024×600, CH32V003). The older non-B `7` board (800×480) uses a CH422G chip and different timings.
