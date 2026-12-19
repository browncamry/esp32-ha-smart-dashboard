# Detailed Setup Guide — Waveshare ESP32-S3-Touch-LCD-7B Home Assistant Dashboard

This guide walks you step-by-step through preparing, compiling, flashing, adopting, and verifying your **Waveshare ESP32-S3-Touch-LCD-7B** (`1024×600`) Smart Climate & EV Charging dashboard with Home Assistant.

---

## 1. What You Need Before Starting

- **Board**: Waveshare **ESP32-S3-Touch-LCD-7B** (`ESP32-S3-WROOM-1-N16R8`, 16 MB Flash, 8 MB Octal PSRAM, 1024×600 capacitive touchscreen)
- **USB-C Data Cable**: Must support **data** (not charge-only). For permanent wall/desk mounting, use a quality **5V 2A (or higher)** USB-C power adapter — the 7-inch backlight plus Wi-Fi can brown out weak 500 mA USB ports.
- **2.4 GHz Wi-Fi Network**: ESP32-S3 only connects to **2.4 GHz** Wi-Fi (not 5 GHz).
- **Home Assistant**: Running on your local network (your backup shows HA `2026.12.2` with Smart Climate, Smart EV, and ESPHome integrations already installed).
- **Project Files** (in `C:\Users\tamt\.gemini\antigravity\scratch\esp32_ha_dashboard\`):
  - `home-dashboard.yaml` — Full ESPHome + LVGL firmware configuration
  - `secrets.yaml.example` — Template for Wi-Fi, OTA, and API credentials

---

## 2. Know Your Board Ports & Buttons

Looking at the back of the **Waveshare ESP32-S3-Touch-LCD-7B**:

| Port / Button | Purpose | What to Use |
| :--- | :--- | :--- |
| **`USB` (Type-C)** | Native ESP32-S3 USB-Serial/JTAG | **Use this port** for flashing and serial logs (matches `hardware_uart: USB_SERIAL_JTAG` in `home-dashboard.yaml`, no extra Windows driver required). |
| **`UART1` (Type-C)** | Onboard USB-to-UART bridge | Backup port only (requires `UART1/UART2` slide switch set to `UART1` and CH343 driver if ever needed). |
| **`BOOT` button** | Forces ESP32-S3 into firmware download mode | Only needed if the flasher cannot auto-reset the board. |
| **`RESET` button** | Reboots the board | Tap once after manual flashing if the screen doesn't start automatically. |

### How to Manually Enter Download (Bootloader) Mode (If Needed)
If your PC does not detect the board or flashing stalls at *"Connecting..."*:
1. Plug the USB-C cable into the **`USB`** port.
2. Press and **hold** the **`BOOT`** button.
3. While holding `BOOT`, tap and release the **`RESET`** button once.
4. Wait 1 second, then release **`BOOT`**.
5. Check Windows **Device Manager -> Ports (COM & LPT)** — you should see **`USB Serial Device (COMx)`**.

---

## 3. Generate Your Credentials (`secrets`)

You will need five secret values (whether using Home Assistant's ESPHome add-on or local CLI):

| Secret Key | What to Put |
| :--- | :--- |
| `wifi_ssid` | Your **2.4 GHz** Wi-Fi network name (exact case) |
| `wifi_password` | Your Wi-Fi password |
| `fallback_ap_password` | Any 8+ character password for the emergency recovery hotspot (`esp32-home-dashboard-fallback`) |
| `ota_password` | Any strong password for future wireless firmware updates |
| `api_encryption_key` | A 32-byte Base64 encryption key for Home Assistant Native API |

### Generating `api_encryption_key`
- **In ESPHome Dashboard**: Clicking **+ NEW DEVICE** automatically generates a valid key you can copy.
- **In Windows PowerShell**: Run the following one-liner to generate a cryptographically random 32-byte Base64 key:
  ```powershell
  $b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
  ```

---

## 4. Choose Your Flashing Method

> **Important Note on RAM**: Compiling ESP-IDF + LVGL for ESP32-S3 takes roughly **1.5–2.5 GB of RAM** and **3–5 minutes** the first time.
> - If your Home Assistant host has **4 GB+ RAM** (Mini PC, NUC, x86 VM, Pi 4/5 4GB+), **Option A** is the easiest.
> - If your Home Assistant runs on a **Raspberry Pi with 1–2 GB RAM**, use **Option B** on your Windows PC so it compiles quickly without running out of memory.

---

### Option A: Flash Using Home Assistant ESPHome Device Builder (Recommended)

#### Step A1 — Install or Update ESPHome Device Builder
1. In Home Assistant, go to **Settings -> Apps / Add-ons -> Add-on Store** and open **ESPHome Device Builder** (install it if not already installed).
2. Make sure it is updated to **version `2025.11.0` or newer** (required for built-in `waveshare_io_ch32v003` and `mipi_rgb` support).
3. Start the add-on and click **Open Web UI**.

#### Step A2 — Add Your Secrets
1. In the top-right corner of the ESPHome Dashboard, click **SECRETS**.
2. Add (or verify) all five keys from [Section 3](#3-generate-your-credentials-secrets):
   ```yaml
   wifi_ssid: "YOUR_2.4GHZ_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   fallback_ap_password: "your-fallback-password"
   ota_password: "your-ota-password"
   api_encryption_key: "PASTE_YOUR_32_BYTE_BASE64_KEY_HERE="
   ```
3. Click **Save**.

#### Step A3 — Create the Device YAML
1. Click **+ NEW DEVICE -> Continue**.
2. Name it `esp32-home-dashboard` (or skip the wizard by creating `/config/esphome/home-dashboard.yaml` using File Editor / Studio Code Server).
3. Click **EDIT** on your new device, delete the starter YAML, and paste the entire contents of `home-dashboard.yaml`.
4. Click **SAVE**.

#### Step A4 — Compile & Flash Over USB-C
1. Click **INSTALL** on `esp32-home-dashboard`.
2. Choose one of the two USB install flows:
   - **Flow 1 (Direct via Browser — requires HA over HTTPS)**:
     - Plug the Waveshare 7B into your Windows PC via the **`USB`** Type-C port.
     - Click **Plug into this computer** -> select the **`USB Serial Device (COMx)`** port -> wait for compile & flash to complete.
   - **Flow 2 (Works on Local HTTP HA — Most Reliable)**:
     - Click **Manual download -> Modern format** (`.factory.bin`).
     - Wait 3–5 minutes for ESPHome to compile the firmware; your browser will download `esp32-home-dashboard.factory.bin`.
     - Plug the Waveshare 7B into your Windows PC via the **`USB`** Type-C port.
     - Open **Google Chrome** or **Microsoft Edge** and go to **[https://web.esphome.io](https://web.esphome.io)**.
     - Click **CONNECT**, pick **`USB Serial Device (COMx)`** (put the board in download mode via `BOOT`+`RESET` if it doesn't connect).
     - Click **INSTALL**, select the downloaded `esp32-home-dashboard.factory.bin` file, and wait ~30 seconds for flashing to finish.
3. Tap the **`RESET`** button on the board (or unplug/replug USB-C). Within 5–10 seconds, the 7-inch dashboard will light up!

---

### Option B: Compile & Flash Directly From Your Windows PC (ESPHome CLI)

Use this option if you prefer compiling locally on Windows or if your Home Assistant server has limited RAM.

#### Step B1 — Install Python & ESPHome CLI
1. Install **Python 3.11 or 3.12** from [python.org](https://www.python.org/downloads/) (check **"Add python.exe to PATH"** during setup).
2. Open **PowerShell** and create a clean virtual environment in your project folder:
   ```powershell
   cd C:\Users\tamt\.gemini\antigravity\scratch\esp32_ha_dashboard
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install --upgrade pip esphome
   esphome version
   ```
   Confirm `esphome version` reports **`2025.11.0` or newer**.

#### Step B2 — Create `secrets.yaml`
1. Copy `secrets.yaml.example` to `secrets.yaml`:
   ```powershell
   Copy-Item secrets.yaml.example secrets.yaml
   ```
2. Open `secrets.yaml` in any editor and fill in your real Wi-Fi SSID, Wi-Fi password, fallback AP password, OTA password, and `api_encryption_key`.

#### Step B3 — Validate, Compile, and Flash
1. Plug the Waveshare 7B into your PC using the **`USB`** Type-C port.
2. Validate the YAML first:
   ```powershell
   esphome config home-dashboard.yaml
   ```
3. Compile and flash directly over USB:
   ```powershell
   esphome run home-dashboard.yaml
   ```
4. When prompted for the serial port, select the **`USB Serial Device (COMx)`** entry.
5. After flashing finishes, ESPHome automatically streams live serial logs so you can confirm:
   - I2C scan detects `0x24` (CH32V003) and `0x5D` or `0x14` (GT911 touch)
   - Wi-Fi connects and prints an IP address
   - Display and LVGL initialize cleanly

*(Optional: Once flashed, you can copy `home-dashboard.yaml` into your Home Assistant `/config/esphome/` folder to manage future wireless OTA updates from HA.)*

---

## 5. Adopt in Home Assistant & Enable Controls (CRITICAL)

Once the ESP32 connects to your Wi-Fi:

1. Open **Home Assistant** -> **Settings -> Devices & Services**.
2. Look for the discovered device **Home Climate & EV Dashboard** under **ESPHome** and click **ADD / CONFIGURE**.
   - *(If it doesn't auto-discover within 30 seconds, click **+ Add Integration -> ESPHome**, enter the device's IP address or `esp32-home-dashboard.local`, and paste your `api_encryption_key`.)*
3. Enter your `api_encryption_key` when prompted and finish adding the device.
4. **CRITICAL — Enable Home Assistant Actions**:
   - Go to **Settings -> Devices & Services -> ESPHome**.
   - Find **Home Climate & EV Dashboard** and click **Configure** (gear icon).
   - Check the box:
     > **[x] Allow the device to perform Home Assistant actions**
   - Click **Submit**.

> **Why is this required?** Home Assistant blocks ESPHome devices from calling services (`switch.turn_on`, `number.set_value`, `button.press`) by default for security. Without this checkbox enabled, the screen will display live values, but tapping switches or buttons will do nothing and log a permission warning in HA.

---

## 6. Post-Install Verification Checklist

Check each item on the physical screen once `HA OK` turns **green** in the top-right corner:

### Navigation & Display
- [ ] Top-right status shows **`HA OK`** in green.
- [ ] **Swipe left** across the cards to smoothly slide from **Climate Control** to **EV Charging**, and **swipe right** to slide back.
- [ ] **Tap** the **`Climate Control`** and **`EV Charging`** top tab headers to confirm direct tap switching also works.

### Tab 1: Climate Control
- [ ] **Automation Enabled** switch reflects `switch.smart_climate_optimizer_automation_enabled`. Toggle it on the screen and verify the switch changes in Home Assistant's **Smart Climate** dashboard (then toggle back).
- [ ] **Current HVAC Mode** displays your live iZone mode (`COOLING`, `HEATING`, `FAN ONLY`, `DRY`, `AUTO`, or `OFF`) along with the `Recommended: ... | Fan: ...` subtitle.
- [ ] **Base Ideal Temp** shows your current `number.smart_climate_optimizer_base_ideal_temperature` (e.g., `24.0 °C`). Tap **`+`** and **`-`** and verify the value updates in Home Assistant in `0.5 °C` increments (`18.0–28.0 °C`).
- [ ] **Live Decision & Planned Actions** shows `ACTIVE` (or `DRY-RUN`), the current strategy, decision reason, and bulleted planned/last actions.

### Tab 2: EV Charging
- [ ] **Automation Enabled** switch reflects `switch.smart_ev_charger_optimizer_automation_enabled` and toggles bidirectionally with Home Assistant.
- [ ] **Target Current** shows the target amperage (`A`) plus live `EV SOC` and `Excess Solar` below it.
- [ ] **Recommended Action** shows `START CHARGING`, `STOP CHARGING`, or `HOLD` along with the active strategy.
- [ ] **Emergency Charge**: Tap **EMERGENCY ON (1 HOUR)** to verify `binary_sensor.smart_ev_charger_optimizer_emergency_charging_active` switches to `ACTIVE` and shows remaining minutes, then tap **EMERGENCY OFF (CANCEL)** to cancel it and return to `INACTIVE`.

### Backlight & Sleep
- [ ] Wait 5 minutes without touching the screen — backlight should dim gently to 20%.
- [ ] Tap the screen once — backlight should immediately brighten back to 85%.
- [ ] In Home Assistant, test `light.esp32_home_dashboard_screen_backlight` to confirm dimming from HA works.

---

## 7. Future Wireless Updates (OTA) & Nighttime Schedule

### Wireless OTA Updates
After the first USB flash, you never need to unplug the display from the wall to update it:
- **ESPHome Dashboard**: Edit `home-dashboard.yaml` -> **SAVE** -> **INSTALL -> Wirelessly**.
- **Local CLI**: Run `esphome run home-dashboard.yaml` and pick the **OTA (`esp32-home-dashboard.local`)** target.

### Optional: Auto-Off Backlight at Night (Home Assistant Automation)
If the screen is mounted in a bedroom or hallway, you can add a simple Home Assistant automation to turn the screen backlight off overnight and back on in the morning:

```yaml
alias: "ESP32 Dashboard — Night Screen Schedule"
mode: single
triggers:
  - trigger: time
    at: "22:30:00"
    id: "night_off"
  - trigger: time
    at: "06:30:00"
    id: "morning_on"
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: "night_off"
        sequence:
          - action: light.turn_off
            target:
              entity_id: light.esp32_home_dashboard_screen_backlight
      - conditions:
          - condition: trigger
            id: "morning_on"
        sequence:
          - action: light.turn_on
            target:
              entity_id: light.esp32_home_dashboard_screen_backlight
            data:
              brightness_pct: 85
```

---

## 8. Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Screen stays black, or dims when brightness increases** | Backlight PWM polarity differs on your board batch | In `home-dashboard.yaml` under `output:` (`lcd_backlight_pwm`), change `inverted: true` to `inverted: false` and re-flash. |
| **Display works, values update, but buttons/switches do nothing** | HA blocked action calls from ESPHome | Go to **Settings -> Devices & Services -> ESPHome -> Home Climate & EV Dashboard -> Configure** and enable **"Allow the device to perform Home Assistant actions"**. |
| **Top-right stays `CONNECTING...` or `HA OFFLINE`** | Device not adopted in HA, or wrong `api_encryption_key` | Check the ESPHome logs for Wi-Fi IP, then adopt the device in HA using the exact `api_encryption_key` from `secrets.yaml`. |
| **Horizontal image tearing, shifting, or random Wi-Fi disconnects** | RGB parallel DMA bandwidth contending with Wi-Fi | In `home-dashboard.yaml` under `display:`, lower `pclk_frequency` from `16MHz` to `14MHz` or `12MHz`. |
| **Touch does not respond** | GT911 I2C reset timing or cable seating | Check serial logs for I2C scan (`0x24` and `0x5D`/`0x14`). Power-cycle the board completely (unplug USB-C for 5 seconds) so the CH32V003 cleanly resets the GT911. |
| **Board reboots repeatedly when Wi-Fi or backlight turns on** | Insufficient USB power supply | Switch to a shorter USB-C cable and a dedicated **5V 2A+** power adapter (avoid unpowered USB hubs or front-panel PC ports). |
| **Compile fails with `waveshare_io_ch32v003` not found** | ESPHome version is older than `2025.11.0` | Update your ESPHome Device Builder add-on or run `pip install --upgrade esphome`. |
| **ESPHome add-on crashes during compile on Raspberry Pi** | Not enough RAM on HA host for ESP-IDF + LVGL | Compile and flash from your Windows PC using **Option B** above. |
| **No image at all despite backlight glowing** | Board might be the older 800×480 non-B `ESP32-S3-Touch-LCD-7` | Check the white silkscreen on the PCB back: it must read **`ESP32-S3-Touch-LCD-7B`**. If it reads `ESP32-S3-Touch-LCD-7` (without `B`), it uses a `ch422g` chip and `800×480` timings instead. |
