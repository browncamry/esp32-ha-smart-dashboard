# Complete Setup & Operations Guide — Waveshare ESP32-S3-Touch-LCD-7B Dashboard

This guide documents **everything done outside of coding** to set up your Windows PC, flash the **Waveshare ESP32-S3-Touch-LCD-7B** (`1024×600`), adopt it in Home Assistant, and push future wireless updates — so you can repeat the entire setup from scratch anytime on a new PC or a new board.

---

## 1. Hardware Summary & Board Ports

- **Board:** Waveshare **ESP32-S3-Touch-LCD-7B** (`ESP32-S3-WROOM-1-N16R8`, 16 MB Flash, 8 MB Octal PSRAM, 7" `1024×600` IPS capacitive touchscreen)
- **Onboard Chips:** GT911 capacitive touch controller (I2C) + CH32V003 I/O expander at `0x24` (handles resets & PWM backlight)
- **Wi-Fi:** 2.4 GHz only (ESP32-S3 does not support 5 GHz Wi-Fi)
- **Power:** Use a **USB-A to USB-C data cable** for flashing. For permanent everyday mounting, use a **5V 2A (or higher)** USB-C power adapter (weak 500 mA ports can brown out when Wi-Fi + 7" backlight run together).

### Back of the Board — Ports & Buttons

| Port / Button | What It Does | When to Use It |
| :--- | :--- | :--- |
| **`USB` (Type-C)** | Native ESP32-S3 USB-Serial/JTAG | **Recommended port** for first-time flashing & serial logs. **No Windows driver needed.** |
| **`UART1` (Type-C)** | Onboard WCH **CH343** USB-to-UART chip | Backup port only. Requires the **WCH CH343SER** Windows driver (`CH343SER.EXE`) and the tiny `UART1/UART2` slide switch set to **`UART1`**. |
| **`BOOT` button** | Enters ESP32-S3 flash/download mode | Required on first flash to override the pre-installed Waveshare factory demo. |
| **`RESET` button** | Reboots the ESP32-S3 | Tap once after flashing finishes to start the dashboard. |

---

## 2. Step-by-Step Windows PC Setup (From Scratch)

You do **not** need to plug the ESP32 into your Home Assistant server, and you do **not** need the Home Assistant ESPHome Device Builder add-on. Everything compiles and flashes directly from your Windows PC.

### Step 1 — Install Git (if not already installed)
ESP-IDF requires Git during compilation. Check if it's installed (`git --version`), or install it via PowerShell:
```powershell
winget install -e --id Git.Git
```

### Step 2 — Install Python 3.12
Open **PowerShell** and run:
```powershell
winget install -e --id Python.Python.3.12
```
*(Alternatively, download Python 3.12 from [python.org/downloads](https://www.python.org/downloads/) and tick **"Add python.exe to PATH"**.)*

> **Important:** **Close and reopen PowerShell** after installing Python so the `py` command is recognized.

### Step 3 — (Optional, Recommended) Enable Windows Long Paths
ESP-IDF toolchain paths on Windows can exceed the legacy 260-character limit. To prevent path warnings or cryptic build errors on future ESP-IDF updates, run this once in an **Administrator PowerShell**, then reboot:
```powershell
Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' LongPathsEnabled 1
```

### Step 4 — Create the Python Virtual Environment & Install ESPHome
In a normal **PowerShell** window:
```powershell
cd C:\Users\tamt\.gemini\antigravity\scratch\esp32_ha_dashboard
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip esphome
esphome version
```
- If PowerShell blocks `Activate.ps1` with a script execution policy error, run this once and retry:
  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  ```
- Confirm `esphome version` is **`2025.11.0` or newer** (tested with **`2026.12.1`**).
- ESPHome automatically downloads the ESP-IDF toolchain, LVGL, Google Roboto fonts, and `esptool` flasher on first compile — no Arduino IDE or PlatformIO install is needed.

---

## 3. Create Your `secrets.yaml`

`secrets.yaml` (and `ha_backup/`) are listed in `.gitignore` so sensitive credentials are never committed to Git.

1. Copy the template file:
   ```powershell
   Copy-Item secrets.yaml.example secrets.yaml
   ```
2. Generate a random 32-byte Base64 Home Assistant API encryption key in PowerShell:
   ```powershell
   $b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
   ```
3. Open `secrets.yaml` and fill in your 5 values:
   ```yaml
   wifi_ssid: "YOUR_2.4GHZ_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   fallback_ap_password: "your-fallback-ap-password"
   ota_password: "your-ota-password"
   api_encryption_key: "PASTE_GENERATED_32_BYTE_BASE64_KEY_HERE="
   ```
   *(Save the `api_encryption_key` — you will paste it into Home Assistant during Step 6.)*

---

## 4. Putting the Board Into USB Download Mode (First Flash Only)

### Why Windows Initially Shows "No Compatible Device"
- Waveshare ships the 7B with a **factory demo pre-installed** on the screen.
- On the 7B board, the native **`USB`** pins (`GPIO19`/`GPIO20`) are shared with the onboard CAN bus (`EXIO5`). While the factory demo is running, it hides the native `USB` port from Windows.
- **Do NOT click "Prepare for first use" on `web.esphome.io`** — it flashes a generic UART0 image and fails with *"Improv Wi-Fi Serial not detected"* on this board. Flash `home-dashboard.yaml` directly instead.

### Exact Download Mode Sequence
1. Connect a **USB-A to USB-C data cable** (not charge-only) from your PC to the board's **`USB`** Type-C port.
2. Press and **hold `BOOT`** on the back of the board.
3. While holding `BOOT`, **tap and release `RESET`** once — **the screen will go blank/black** (this confirms the factory demo has stopped and the ESP32-S3 is in bootloader mode).
4. **Release `BOOT`**.
5. *(Optional check)* Press `Win + X` -> **Device Manager** -> **Ports (COM & LPT)** and confirm **`USB JTAG/serial debug unit (COMx)`** or **`USB Serial Device (COMx)`** appears.

---

## 5. First-Time Compile & USB Flash

With your `.venv` activated inside `C:\Users\tamt\.gemini\antigravity\scratch\esp32_ha_dashboard`:

1. **Validate the YAML** (fast sanity check):
   ```powershell
   esphome config home-dashboard.yaml
   ```
2. **Compile the firmware** (first run downloads ESP-IDF 6.1.1 + LVGL + fonts and takes ~3–5 minutes; later incremental rebuilds take ~15 seconds):
   ```powershell
   esphome compile home-dashboard.yaml
   ```
3. **Flash over USB** (with the board in download mode from Section 4):
   ```powershell
   esphome run home-dashboard.yaml
   ```
   - When prompted for the port, select your **`USB Serial Device (COMx)`** / **`USB JTAG/serial debug unit (COMx)`** entry.
   - *(Browser fallback: if you ever want to flash the compiled file from Chrome/Edge instead, open **[https://espressif.github.io/esptool-js/](https://espressif.github.io/esptool-js/)**, connect to your COM port, set Flash Address to **`0x0`**, select `.esphome\build\esp32-home-dashboard\build\firmware.factory.bin`, and click **Program**.)*
4. Once flashing reaches 100%, **tap `RESET`** once on the back of the board.
5. Within 5–10 seconds, the Climate & EV dashboard boots and joins your Wi-Fi!
6. Unplug from your PC whenever ready and plug into a **5V 2A+ USB-C wall charger**.

---

## 6. Home Assistant Adoption & Enabling Controls (CRITICAL)

1. In Home Assistant, go to **Settings -> Devices & Services**.
2. Look under **ESPHome** for the newly discovered **`Home Climate & EV Dashboard`** and click **ADD / CONFIGURE**.
   - *(If it doesn't auto-discover within 30 seconds: click **+ Add Integration -> ESPHome**, enter the device's IP address or `esp32-home-dashboard.local`, and paste your `api_encryption_key`.)*
3. Paste your `api_encryption_key` from `secrets.yaml` and finish adding the device.
4. **CRITICAL STEP — Allow the Screen to Control Home Assistant:**
   - Go to **Settings -> Devices & Services -> ESPHome**.
   - Next to **`Home Climate & EV Dashboard`**, click **Configure** (gear icon).
   - Tick the checkbox:
     > **[x] Allow the device to perform Home Assistant actions**
   - Click **Submit**.

> **Why this is essential:** Home Assistant disables outbound actions from new ESPHome devices by default. Without this checkbox enabled, sensors will display live values on the screen, **but tapping Base Ideal Temp `-`/`+`, Automation Enabled switches, or Emergency Charge buttons will be silently rejected by Home Assistant.**

---

## 7. Everyday Wireless Updates (OTA) & Logs

After the first USB flash, **you never need to connect a USB cable again**. Every time you edit `home-dashboard.yaml`, open PowerShell and run:

```powershell
cd C:\Users\tamt\.gemini\antigravity\scratch\esp32_ha_dashboard
.\.venv\Scripts\Activate.ps1
esphome compile home-dashboard.yaml
esphome upload home-dashboard.yaml
```
Select the **OTA (`esp32-home-dashboard.local`)** option when prompted.

### Handy Daily CLI Commands
| Command | What It Does |
| :--- | :--- |
| `esphome config home-dashboard.yaml` | Checks YAML syntax without compiling |
| `esphome compile home-dashboard.yaml` | Compiles firmware only (fast incremental builds ~15s) |
| `esphome upload home-dashboard.yaml` | Pushes compiled firmware wirelessly via OTA and exits cleanly |
| `esphome run home-dashboard.yaml` | Compiles, uploads, and stays attached to stream live wireless logs (`Ctrl+C` to exit) |
| `esphome logs home-dashboard.yaml` | Connects wirelessly to view live device logs without reflashing |

> **Tip on `esphome run` vs `esphome upload`:** `esphome run` attaches your PC as a second API client to stream logs until you press `Ctrl+C`. Use `esphome upload` when you just want to push an update and exit cleanly.

---

## 8. Optional Home Assistant Automation — Night Screen Off/On

Your screen's backlight is exposed in Home Assistant as `light.esp32_home_dashboard_screen_backlight` (and automatically dims to 20% after 5 minutes idle, waking to 85% on touch). To turn it completely off overnight:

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

## 9. Troubleshooting Reference (Lessons Learned)

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| **"No compatible devices found"** on USB | Factory demo took over `EXIO5` (USB/CAN), charge-only cable, or USB-C-to-USB-C cable negotiation | 1) Use a **USB-A to USB-C data cable** on the **`USB`** port. 2) Enter download mode (**hold `BOOT` -> tap `RESET` -> screen goes blank -> release `BOOT`**). 3) Or flash via `UART1` with slide switch on `UART1` + **WCH CH343SER** driver. |
| **"Improv Wi-Fi Serial not detected"** on `web.esphome.io` | Clicked *"Prepare for first use"*, or `web.esphome.io` probed Improv after flashing | Skip *"Prepare for first use"*. Flash via `esphome run home-dashboard.yaml` or `https://espressif.github.io/esptool-js/` at `0x0`. |
| **Sensors display, but buttons/switches don't change HA** | HA action permission is off by default | **Settings -> Devices & Services -> ESPHome -> Home Climate & EV Dashboard -> Configure** -> enable **"Allow the device to perform Home Assistant actions"**. |
| **PowerShell blocks `Activate.ps1`** | Windows default script execution policy | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once. |
| **ESP-IDF long path warning on Windows** | Windows 260-char path limit | Run `Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' LongPathsEnabled 1` in Admin PowerShell and reboot. |
| **Backlight inverted or black screen** | PWM polarity difference on board revision | In `home-dashboard.yaml` under `output:` (`lcd_backlight_pwm`), flip `inverted: true` to `inverted: false` and re-upload. |
| **Screen tears or Wi-Fi drops** | Parallel RGB DMA contending with Wi-Fi | Lower `pclk_frequency` in `home-dashboard.yaml` from `16MHz` to `14MHz` or `12MHz`. |
| **Random reboots when screen turns on** | Weak USB power source | Use a shorter cable and a dedicated **5V 2A+** USB-C wall adapter. |
| **Touch unresponsive after power glitch** | GT911 I2C reset state | Unplug USB-C for 5 seconds and plug back in so the CH32V003 cleanly resets the GT911. |
