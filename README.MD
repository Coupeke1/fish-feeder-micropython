# FishFeeder 3000

**An automated MicroPython-powered fish feeder with configurable feeding schedules, RTC persistence, WiFi connectivity,
and servo-based dispensing.**

The FishFeeder 3000 is a fully autonomous feeding device built using MicroPython. It supports scheduled feeding times
stored in RTC NVRAM, manual feed triggering, WiFi connectivity for remote configuration, and accurate time
synchronization via NTP.

Originally, remote control through an Android application was planned, but the feature was not completed as the project
eventually became unnecessary.

---

## Features

### **Automated scheduled feeding**

* Up to **18 feeding times** per day
* Each time slot includes **hour, minute, and feed duration** (in deciseconds)
* Times stored in DS1307 RTC NVRAM (persistent across reboots)

### **Manual dispensing**

* Physical push-button to trigger feeding
* Remote triggering over network (socket command `m`)

### **Real-Time Clock (DS1307)**

* Tracks date and time autonomously
* Custom driver for reading/writing time & NVRAM
* NTP synchronization when WiFi is available
* Avoids sync if feeding is happening within ±5 minutes

### **WiFi connectivity**

* Connects to WiFi via SSID/password from `wifi_secrets.py`
* Creates a server socket (default port `2390`) for remote configuration
* Includes a UDP broadcast beacon announcing its availability

### **Servo-based dispensing**

* Continuous-rotation servo (e.g., FS5106R)
* Controllable rotation duration via PWM
* Separate servo control thread for accurate timing

---

## Project Architecture

```
FishFeeder 3000
│
├── main.py                     -> Application entrypoint + main loop
│
├── tools.py                    -> WiFi connect, NTP sync, socket setup, time helpers
│
├── hardware_controller.py      -> Servo motor + button handling
│   ├── start_servo()
│   ├── stop_servo()
│   ├── check_button()
│   └── check_feeding_time()
│
├── feeding_time_handler.py     -> Schedule management + network protocol
│   ├── get/set/erase feeding times
│   ├── NVRAM persistence (18 slots)
│   └── socket protocol for remote client
│
├── ds1307.py                   -> RTC driver + NVRAM read/write
│
├── beacon.py                   -> Broadcasts listening port
│
└── wifi_secrets.py (ignored)   -> WiFi credentials
```

---

## Hardware Requirements

| Component                   | Purpose                          |
|-----------------------------|----------------------------------|
| ESP32 / Raspberry Pi Pico W | MicroPython execution + WiFi     |
| DS1307 RTC module           | Real-time clock + 56 bytes NVRAM |
| Continuous rotation servo   | Feeds the fish                   |
| Push-button                 | Manual feeding                   |
| I2C wires                   | RTC communication                |
| 5V power supply             | Servo & board power              |

### Pin usage (example)

| Function     | Pin     |
|--------------|---------|
| Servo signal | GPIO 21 |
| Button       | GPIO 20 |
| I2C SDA      | GPIO 16 |
| I2C SCL      | GPIO 17 |

---

## WiFi & Networking

### Server Socket

The feeder opens a TCP server on **port 2390**.

### Command Protocol

| Command | Bytes | Meaning                                          |
|---------|-------|--------------------------------------------------|
| `u`     | 1     | Request all feeding times                        |
| `c`     | 5     | Create/update: `c index hour minute deciseconds` |
| `d`     | 2     | Delete: `d index`                                |
| `m`     | 2     | Manual feed: `m deciseconds`                     |

Response for `u`, `c`, `d` returns **18 × (hour, minute, deciseconds)**.

---

## Time Synchronization (NTP)

* Runs at boot if WiFi available
* Repeats every hour
* Skips sync if within ±5 minutes of a feeding event

---

## Installation & Setup

### 1. Flash MicroPython

Install MicroPython on your board.

### 2. Upload Files

Transfer all `.py` files to the device.

### 3. Add WiFi Credentials

Create `wifi_secrets.py`:

```python
ssid = "YOUR_SSID"
password = "YOUR_PASSWORD"
```

### 4. Run

Reboot the device; it will start feeding according to schedule.

---

## Core Logic Summary

* **Main loop:** handles networking, reconnection, beacons, and timing
* **Hardware controller thread:** accurate servo timing + button debounce
* **RTC driver:** stable NVRAM + BCD conversions

---

## Example Feeding Schedule

Slot 0: 08:00 for 1.2 seconds
Slot 1: 20:00 for 0.9 seconds

```
index | hour | minute | deciseconds
0       08      00        12
1       20      00         9
```

---

## Limitations / Future Work

* No finished mobile app
* No web dashboard
* Servo performance depends on stable power

---

