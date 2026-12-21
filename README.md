# 🎤 EBJRemote — SongHub 4x5 Buttons (Single-File BIN)

Dual-mode (**Wi-Fi WebSocket + Bluetooth HID**) karaoke remote firmware for **SongHub**, distributed as single-file `.bin` builds for **ESP32-C3** and **ESP32 WROVER** with a **4×5 Matrix Keypad** and **16×2 I2C LCD (`0x27`)**.

## 📦 Firmware Files
- `ESP32-C3-Songhub-Buttons-4x5.bin` — ESP32-C3 build
- `ESP32-Wrover-Songhub-Buttons-4x5.bin` — ESP32 WROVER / classic ESP32 build

## ⚡ Flashing (Download BIN + ESP32 Flasher — PC & Android)
1. Download the `.bin` for your board from this repository (`ESP32-C3-Songhub-Buttons-4x5.bin` or `ESP32-Wrover-Songhub-Buttons-4x5.bin`).
2. Connect your board via USB (on Android, use a data-capable OTG cable/adapter; on PC, install the USB-UART/CDC driver if needed).
3. **PC Flashing:** Open an ESP32 Flasher tool (such as ESP Flash Download Tool or `esptool`), select the downloaded `.bin`, set the offset to **`0x0`** (or **`0x10000`** if flashing app-only over an existing bootloader/partition table), and flash.
4. **Android Flashing:** Open an Android ESP32 Flasher app (such as a USB-OTG ESP32 flasher app), load the `.bin`, set the offset to **`0x0`** (or **`0x10000`** for app-only), and flash.

## 📄 Song List Converter & TSV Upload (`songs.tsv`)
1. **Convert XLS/XLSX to `songs.tsv`:** Open the converter page https://github.com/Ryusukilight/SonghubRemote-DualBoot-C3-WROVER-4x5buttons/blob/main/XLS_to_TSV_for_button_type.html, load your Excel file containing the **`Song List`** sheet with `NUMBER`, `TITLE`, and `ARTIST` columns, and download the sorted **`songs.tsv`**.
2. **Connect to the Remote AP:** Power on the board in **Wi-Fi Mode**, connect your phone/PC to **`EBJRemote`** (`EBJ12345`), and open **`http://192.168.4.1`**.
3. **Upload via Web UI:** Open **⚙ Settings → Song List OTA Update**, choose your `songs.tsv` file, and click **Upload Song List**.
4. **Index Build:** The firmware writes `/songs.tsv` to LittleFS and builds `/songs.idx` automatically (you can also check status/reindex via Serial at `115200` baud).

## 🔌 Wiring (4×5 Keypad & I2C LCD)

### ESP32-C3
| Wire | Pin | Variable | Keys / Notes |
| :--- | :--- | :--- | :--- |
| Row 1 | GPIO 0 | `rowPins[0]` | `M`, `1`, `2`, `3`, `R` |
| Row 2 | GPIO 1 | `rowPins[1]` | `B`, `4`, `5`, `6`, `C` |
| Row 3 | GPIO 3 | `rowPins[2]` | `+`, `7`, `8`, `9`, `V` |
| Row 4 | GPIO 4 | `rowPins[3]` | `-`, `S`, `0`, `P`, `N` |
| Col 1 | GPIO 5 | `colPins[0]` | `M`, `B`, `+`, `-` |
| Col 2 | GPIO 10 | `colPins[1]` | `1`, `4`, `7`, `S` |
| Col 3 | GPIO 20 | `colPins[2]` | `2`, `5`, `8`, `0` |
| Col 4 | GPIO 21 | `colPins[3]` | `3`, `6`, `9`, `P` |
| Col 5 | GPIO 2 | `colPins[4]` | `R`, `C`, `V`, `N` |
| LCD SDA / SCL | GPIO 6 / GPIO 7 | `I2C_SDA_PIN` / `I2C_SCL_PIN` | 16×2 I2C LCD (`0x27`) |

### ESP32 WROVER
| Wire | Pin | Variable | Keys / Notes |
| :--- | :--- | :--- | :--- |
| Row 1 | GPIO 13 | `rowPins[0]` | `M`, `1`, `2`, `3`, `R` |
| Row 2 | GPIO 14 | `rowPins[1]` | `B`, `4`, `5`, `6`, `C` |
| Row 3 | GPIO 27 | `rowPins[2]` | `+`, `7`, `8`, `9`, `V` |
| Row 4 | GPIO 26 | `rowPins[3]` | `-`, `S`, `0`, `P`, `N` |
| Col 1 | GPIO 25 | `colPins[0]` | `M`, `B`, `+`, `-` |
| Col 2 | GPIO 33 | `colPins[1]` | `1`, `4`, `7`, `S` |
| Col 3 | GPIO 32 | `colPins[2]` | `2`, `5`, `8`, `0` |
| Col 4 | GPIO 18 | `colPins[3]` | `3`, `6`, `9`, `P` |
| Col 5 | GPIO 19 | `colPins[4]` | `R`, `C`, `V`, `N` |
| LCD SDA / SCL | GPIO 21 / GPIO 22 | `I2C_SDA_PIN` / `I2C_SCL_PIN` | 16×2 I2C LCD (`0x27`) |

## 🔐 Registration & Setup
1. Power on the board (press `0` in the first 10s to toggle Wi-Fi/BLE, `9` to toggle BLE PIN `123456`).
2. Connect to Wi-Fi AP **`EBJRemote`** (`EBJ12345`) and open **`http://192.168.4.1`**.
3. Copy your **HWID** (shown on the modal, LCD, or `115200` Serial), send it to the developer for a v`88` key, enter **`OK88-...`**, and wait for reboot.
4. In **⚙ Settings**, configure Home Wi-Fi, SongHub Host IP/Port (`48080`)/Path (`/`), Soundboard IDs, or upload a sorted `songs.tsv`. For Bluetooth mode, pair with **`EBJRemote`**.

## 👨‍💻 Developer
**Electronicsbuilds by ArnelJr** — [Facebook Page](https://www.facebook.com/Arneljreasybuild) · [Support](https://www.facebook.com/ryusukilight) · [GitHub](https://github.com/Ryusukilight)
