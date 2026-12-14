# GSM-GPRS-GNSS-HAT-SIM868

# Waveshare GSM/GPRS/GNSS HAT (SIM868) — Setup & Testing Guide

Complete hardware setup, serial terminal testing, and Raspberry Pi 4 integration guide for the **Waveshare GSM/GPRS/GNSS HAT (SKU: 13460)** powered by the **SIMCom SIM868** module.

---

## Features & Specifications

* **Module:** SIMCom SIM868 (Quad-band GSM/GPRS 850/900/1800/1900MHz, GNSS, Bluetooth 3.0)
* **GNSS Support:** GPS, GLONASS, BeiDou, Galileo, QZSS
* **USB-to-UART Bridge:** Onboard Silicon Labs CP2102 (Micro-USB interface)
* **SIM Card Slot:** Standard (Full-size) SIM slot on the underside of the PCB *(supports 2G-capable SIM cards; disable SIM PIN before use)*
* **Default Baud Rate:** `115200 bps`
* **Compatibility:** Raspberry Pi 40-pin GPIO header or standalone PC/Linux testing via USB

---

## Hardware Setup & Jumper Configuration

### 1. Antenna Connections
Connect all three antennas firmly before powering on the board:
* **`GSM` (SMA):** Connect the black stub GSM antenna.
* **`GNSS` (IPEX-to-SMA):** Snap the IPEX connector onto the `GNSS` port and screw on the external active GPS puck antenna (place the flat side facing the sky/window for satellite lock).
* **`Bluetooth` (IPEX):** Snap the thin wire antenna onto the `Bluetooth` port.

### 2. UART Selection Jumpers (`A` / `B` / `C`)
Configure the two yellow jumper caps on the board depending on how you connect the HAT:

| Jumper Position | Connection Mode | Use Case |
| :--- | :--- | :--- |
| **`A` (`USB - SIM868`)** | PC / Laptop USB $\leftrightarrow$ SIM868 | Testing directly on Ubuntu/Windows via Micro-USB (`/dev/ttyUSB0`) |
| **`B` (`Pi - SIM868`)** | Raspberry Pi GPIO $\leftrightarrow$ SIM868 | Mounted directly on Raspberry Pi 4 40-pin header (`/dev/serial0`) |
| **`C` (`USB - Pi`)** | PC USB $\leftrightarrow$ Raspberry Pi GPIO | Accessing Raspberry Pi serial console via USB |

### 3. Status LED Indicators

| LED | Meaning | Normal Behavior |
| :--- | :--- | :--- |
| **`PWR`** | Power Indicator | Solid ON when USB or Raspberry Pi power is supplied |
| **`STA`** | Module Status | Solid ON after pressing `PWRKEY` to boot the SIM868 chip |
| **`NET`** | GSM Network Status | **Fast blink (1s):** Searching for network / No SIM inserted<br>**Slow blink (3s):** Registered on 2G cellular network |
| **`PPS`** | GPS Fix Status | **OFF:** Searching for satellites<br>**Blinking (1s):** 3D GNSS/GPS position fix acquired |
| **`TX` / `RX`** | UART Activity | Flashes during serial data transmission |

---

## 1. Testing on Ubuntu (via Micro-USB)

1. Set the yellow jumpers to **`A` (`USB - SIM868`)**.
2. Connect the Micro-USB cable from the **`USB TO UART`** port to your Ubuntu machine.
3. Press and hold the **`PWRKEY`** push button on the board for **1–2 seconds** until the `STA` and `NET` LEDs turn on.

### Ubuntu Terminal Commands

```bash
# 1. Verify the CP2102 USB-to-UART device is detected
ls /dev/ttyUSB*

# 2. (Optional) Check kernel logs if /dev/ttyUSB0 does not appear
dmesg | grep -i cp210x

# 3. Install 'screen' serial terminal if not already installed
sudo apt update && sudo apt install -y screen

# 4. Grant serial port access to your user (re-login required after running once)
sudo usermod -a -G dialout $USER

# 5. Open the serial terminal at 115200 baud
sudo screen /dev/ttyUSB0 115200
```

> **Exiting `screen`:** Press `Ctrl + A`, release both keys, press `K`, and then press `Y` to confirm.

If a background `screen` session remains locked, list and terminate it with:
```bash
sudo screen -ls
sudo killall screen
```

---

## 2. Deployment on Raspberry Pi 4 (via GPIO UART)

### Hardware Mounting
1. Disconnect power and move the two yellow jumpers from **`A`** to **`B` (`Pi - SIM868`)**.
2. Attach the brass standoffs to prevent the HAT pins from shorting against the Raspberry Pi's HDMI/USB ports, then press the HAT firmly onto the **40-pin GPIO header**.
3. Power the Raspberry Pi 4 using an official **5V 3A** power supply (the SIM868 draws up to ~2A peak current during GSM transmission bursts).

### Enable Hardware UART on Raspberry Pi OS

```bash
sudo raspi-config
```
Navigate to **Interface Options** $\rightarrow$ **Serial Port**:
1. *"Would you like a login shell to be accessible over serial?"* $\rightarrow$ **No**
2. *"Would you like the serial port hardware to be enabled?"* $\rightarrow$ **Yes**
3. Select **Finish** and reboot:
   ```bash
   sudo reboot
   ```

### Verify Serial Port & Install Tools

```bash
# Confirm /dev/serial0 maps to /dev/ttyS0
ls -l /dev/serial* /dev/ttyS0

# Install serial tools and pyserial
sudo apt update
sudo apt install -y screen minicom python3-serial

# Allow non-root serial access
sudo usermod -a -G dialout $USER
```

### Booting the SIM868 on Raspberry Pi 4

You can power on the module either by holding the onboard **`PWRKEY`** button for 1–2 seconds or via software using **GPIO 4** (`P4`):

```bash
# Toggle SIM868 power via GPIO 4 (Raspberry Pi OS Bookworm / Trixie)
pinctrl set 4 op dl && sleep 2 && pinctrl set 4 op dh

# Connect via serial monitor to verify
screen /dev/serial0 115200
```

---

## 3. AT Commands Reference

Send these commands in the serial terminal (`115200` baud, `CR+LF`):

| Category | AT Command | Description & Expected Response |
| :--- | :--- | :--- |
| **Handshaking** | `AT` | Check serial communication $\rightarrow$ `OK` |
| **Device Info** | `ATI` | Display module model and firmware version |
| **Signal Quality** | `AT+CSQ` | Check GSM signal (`0–31`; `99` = no signal) $\rightarrow$ `+CSQ: 26,0` |
| **SIM Status** | `AT+CPIN?` | Verify SIM readiness $\rightarrow$ `+CPIN: READY` |
| **Network Reg** | `AT+CREG?` | Check network registration (`1` = home, `5` = roaming) $\rightarrow$ `+CREG: 0,1` |
| **Operator** | `AT+COPS?` | Display connected cellular carrier name |
| **GNSS Power ON** | `AT+CGNSPWR=1` | Turn on GPS/GNSS receiver $\rightarrow$ `OK` |
| **GNSS Info** | `AT+CGNSINF` | Read UTC timestamp, Latitude, Longitude, Speed $\rightarrow$ `+CGNSINF: 1,1,20261214165503.000,6.927100,79.861200,...` |
| **GNSS Power OFF** | `AT+CGNSPWR=0` | Turn off GPS/GNSS receiver to save power $\rightarrow$ `OK` |
| **SMS Text Mode** | `AT+CMGF=1` | Set SMS format to plain text $\rightarrow$ `OK` |
| **Send SMS** | `AT+CMGS="+947XXXXXXXX"` | Wait for `>` prompt, type message, and press `Ctrl + Z` |
| **Read All SMS** | `AT+CMGL="ALL"` | List all stored SMS messages on the SIM |
| **Dial Voice Call** | `ATD+947XXXXXXXX;` | Initiate a voice call (trailing `;` is required) |
| **Hang Up Call** | `ATH` | Terminate active call $\rightarrow$ `OK` |
| **Safe Shutdown** | `AT+CPOWD=1` | Power down the SIM868 module cleanly $\rightarrow$ `NORMAL POWER DOWN` |

---

## 4. Python Starter Script (Raspberry Pi 4)

Ensure `screen` is closed before running Python scripts so `/dev/serial0` is not locked.

```python
import time
import serial

SERIAL_PORT = "/dev/serial0"
BAUD_RATE = 115200


def send_at(ser: serial.Serial, command: str, delay: float = 1.0) -> str:
    ser.write((command + "\r\n").encode("utf-8"))
    time.sleep(delay)
    return ser.read_all().decode("utf-8", errors="ignore").strip()


def parse_gnss(response: str) -> dict | None:
    for line in response.splitlines():
        if line.startswith("+CGNSINF:"):
            parts = line.replace("+CGNSINF:", "").strip().split(",")
            if len(parts) >= 5 and parts[0] == "1" and parts[1] == "1":
                return {
                    "utc_time": parts[2],
                    "latitude": float(parts[3]),
                    "longitude": float(parts[4]),
                    "altitude_m": parts[5],
                    "speed_kmh": parts[6],
                }
    return None


def main():
    with serial.Serial(SERIAL_PORT, BAUD_RATE, timeout=1) as ser:
        print("AT Check:", send_at(ser, "AT"))
        print("Signal:", send_at(ser, "AT+CSQ"))
        print("Enable GNSS:", send_at(ser, "AT+CGNSPWR=1"))

        time.sleep(2)
        gnss_raw = send_at(ser, "AT+CGNSINF")
        print("Raw GNSS:", gnss_raw)

        fix = parse_gnss(gnss_raw)
        if fix:
            print(f"GPS Fix -> Lat: {fix['latitude']}, Lon: {fix['longitude']}")
        else:
            print("Waiting for satellite fix (place GNSS antenna near a window/outdoors).")


if __name__ == "__main__":
    main()
```

---

## Troubleshooting

* **`+CGNSINF: 1,0,...` (No GPS Fix):** The second field `0` means satellites are not locked yet. Move the active GPS puck antenna outdoors or near an open window with a clear view of the sky; cold-start fixes typically take 30–60 seconds until the `PPS` LED starts blinking.
* **`/dev/ttyUSB0` missing on Ubuntu:** On some Ubuntu installations, the `brltty` Braille display daemon claims CP210x USB devices. Remove it with `sudo apt remove brltty` and reconnect the USB cable.
* **Port Busy Error in Python:** Close any active `screen` or `minicom` sessions occupying `/dev/serial0` or `/dev/ttyUSB0` before executing Python scripts.
