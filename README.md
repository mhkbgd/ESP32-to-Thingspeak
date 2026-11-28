# ESP32 Hall Sensor to ThingSpeak

ESP-IDF firmware for the ESP32 that reads the chip's built-in **hall effect sensor** and
uploads the readings to a [ThingSpeak](https://thingspeak.com/) channel over WiFi, where you
can watch them on a live chart. It uses two FreeRTOS tasks pinned to different CPU cores.

## How it works

```
Core 0: "Hall sensor reader"            Core 1: "Hall sensor write"
  read hall_sens_read() once a second     wait until a new average is ready
  after 10 readings: store the average    sync the clock over SNTP (pool.ntp.org)
  and wake the writer task  ───────────►  HTTP GET api.thingspeak.com/update.json
                                            ?api_key=<write key>&field1=<average>
                                          print the response, then sleep again
```

- **WiFi**: connects as a station and reconnects automatically if the connection drops.
- **Time**: on the first upload the clock is set over SNTP and printed in the log.
- **Upload**: a plain HTTP request over a lwIP socket sends the average to `field1` of your
  channel, roughly every 10 to 20 seconds. A free ThingSpeak channel accepts one update every
  15 seconds, so an occasional update may be refused (the response body is then `0`).

## Hardware

- Any original **ESP32** board (for example ESP32-DevKitC). The built-in hall sensor only exists
  on the original ESP32, not on the S2, S3, C3 or later chips.
- A USB cable. No extra sensors needed. Hold a magnet near the chip to see the values change.

## Requirements

- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) **v3.3 or v4.x**. The code uses
  the older WiFi and event APIs (`esp_event_loop_init`, `tcpip_adapter_init`, `hall_sens_read`),
  which were removed in ESP-IDF v5.
- A free [ThingSpeak](https://thingspeak.com/) account with a channel that has **Field 1** enabled.

## Setup and flashing

1. **Install ESP-IDF** (v4.4 is a good choice) by following the
   [get started guide](https://docs.espressif.com/projects/esp-idf/en/v4.4/esp32/get-started/index.html),
   and open a terminal where `idf.py` works.

2. **Clone the project.**

   ```bash
   git clone https://github.com/mhkbgd/ESP32-to-Thingspeak.git
   cd ESP32-to-Thingspeak
   ```

3. **Set your WiFi and ThingSpeak details.**

   ```bash
   idf.py menuconfig
   ```

   Open **Example Configuration** and fill in:

   | Setting | Value |
   | --- | --- |
   | WiFi SSID | Your WiFi network name |
   | WiFi password | Your WiFi password |
   | ThingSpeak Write API key | From your channel's **API Keys** tab |

   The values are saved in `sdkconfig`. Don't commit your real ones.

4. **Build, flash and watch the log.** Replace the port with yours (`COM3` on Windows,
   `/dev/ttyUSB0` on Linux, `/dev/cu.usbserial-*` on macOS).

   ```bash
   idf.py -p /dev/ttyUSB0 flash monitor
   ```

   On ESP-IDF v3.3 use the legacy build instead: `make menuconfig` and `make flash monitor`.

5. **Open your ThingSpeak channel.** New points should show up on the Field 1 chart every
   10 to 20 seconds. Press `Ctrl+]` to leave the monitor.

## Project structure

```
main/
├── blink.c             Firmware: WiFi, hall sensor task, ThingSpeak upload task, SNTP
├── Kconfig.projbuild   The "Example Configuration" menu (WiFi, API key, GPIO)
└── CMakeLists.txt
CMakeLists.txt, Makefile   ESP-IDF project files (CMake and legacy make)
sdkconfig                  Saved project configuration
```

The project started from the ESP-IDF *blink*, *http_request* and *sntp* examples, which is
why the source file is still called `blink.c`.
