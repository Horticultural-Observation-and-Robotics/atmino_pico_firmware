# Atmino pico Firmware

Firmware for the atmino controller within our HORTIS Platform (Horticulture Observation and Robotics Testbed for Intelligent Systems).

It reads the environment sensors and publishes them over MQTT. Wi-Fi and the MQTT broker are configured
from a phone or browser; nothing is hard-coded.

**Download** the latest version from [Releases](https://github.com/Horticultural-Observation-and-Robotics/atmino_pico_firmware/releases/latest) (see
[Installing the firmware](#installing-the-firmware)); [CHANGES.md](CHANGES.md) lists what changed in each version. The USB
console prints the version at start-up (`[BOOT] atmino firmware v1.0.1 ...`), and `picotool info build/atmino.uf2` shows it for
a build.

Built on:

| Library | Version | Purpose |
|---|---|---|
| [pico_captive_connect](https://github.com/mohas95/pico_captive_connect) | v0.2.0 | Wi-Fi setup portal, MQTT, automatic reconnection |
| [pico_common_sensors_lib](https://github.com/mohas95/pico_common_sensors_lib) | v0.2.0 | Sensor drivers |

---

## Hardware

| Sensor | Interface | Pins |
|---|---|---|
| SHT35 (temperature, humidity) | I2C0 @ 100 kHz, address 0x44 | SDA GPIO 4, SCL GPIO 5 |
| SenseAir K30 (CO2) | I2C1 @ 100 kHz, address 0x68 | SDA GPIO 6, SCL GPIO 7 |
| PAR sensor (analog) | ADC0 | GPIO 26 |

The K30 draws 300+ mA peaks while sampling, so power it from a supply that can deliver that.

---

## Installing the firmware

### From a release (no tools needed)

1. Open the [latest release](https://github.com/Horticultural-Observation-and-Robotics/atmino_pico_firmware/releases/latest) and download the `.uf2` file for your board:

   | Board | File |
   |---|---|
   | Raspberry Pi Pico 2 W | `atmino-<version>-pico2_w.uf2` |
   | Raspberry Pi Pico W | `atmino-<version>-pico_w.uf2` |

   The two aren't interchangeable: a file built for the other board won't run.
   (The `.elf` files are the same builds with debugging information, for a debug probe.)
2. Hold the **BOOTSEL** button while plugging the Pico into USB. It appears as a USB drive named
   **RP2350** (Pico 2 W) or **RPI-RP2** (Pico W).
3. Copy the `.uf2` file onto that drive. The Pico restarts with the new firmware by itself.

Updating works the same way. The Wi-Fi, MQTT and hostname settings are kept: they live in the
last 64 KB of flash, outside the firmware. Read [CHANGES.md](CHANGES.md) first: a new **major**
version (2.0.0) means something that talks to the node, like HORTIS, may need updating too.

To check the version, open the USB serial console (`screen /dev/ttyACM0`, PuTTY, Thonny, or the
Arduino serial monitor) and reset the Pico: it prints `[BOOT] atmino firmware v1.0.1 ...`.
To check a download, compare it with the release's `SHA256SUMS`:
`sha256sum -c SHA256SUMS --ignore-missing`.

Then continue with the first-time setup below (Wi-Fi, broker and hostname).

### Building from source

You need the ARM compiler, CMake and git. On Ubuntu or Raspberry Pi OS:

```bash
sudo apt install gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib cmake ninja-build git
```

```bash
git clone https://github.com/Horticultural-Observation-and-Robotics/atmino_pico_firmware.git
cd atmino_pico_firmware
# the libraries' addresses in .gitmodules are SSH (git@github.com:...); this fetches them over HTTPS
# instead, so no GitHub SSH key is needed
git -c url."https://github.com/".insteadOf=git@github.com: submodule update --init --recursive

export PICO_SDK_FETCH_FROM_GIT_TAG=2.3.1   # the Pico SDK release the official builds use
cmake -S . -B build -G Ninja               # Pico 2 W; add -DPICO_BOARD=pico_w for a Pico W
cmake --build build
```

The result is `build/atmino.uf2`; flash it as above. The first build downloads the Pico SDK and
builds picotool, which takes a few minutes. If you already have the Pico SDK,
`export PICO_SDK_PATH=/path/to/pico-sdk` before `cmake` to use it instead. Use a separate build
folder per board (`-B build-pico_w`), since CMake remembers the board of a folder.

> **Note:** use `git submodule update --init --recursive` **without** `--remote`. `--remote` pulls whatever is
> newest on the libraries' main branch, so two builds of the same firmware commit can end up with
> different library code. Without it, you get exactly the library versions this firmware was tested with.

### For maintainers

Releasing a new version and updating the libraries: see [RELEASING.md](RELEASING.md).

---

## First-time setup

1. Power the Pico. With no saved Wi-Fi, it starts a setup network called **PicoSetup** (password `pico1234`).
2. Join it from a phone or laptop and open http://192.168.4.1/. Enter your Wi-Fi details.
3. The Pico reboots and joins your network. Find its IP in your router (hostname `pico-XXXXXX`)
   and open `http://<ip>/` to set the MQTT broker's IP address and port.
4. On the same page, give the node a **hostname** that says where it is, e.g. `atmino-room1`. It
   names the node in its MQTT topic (below), in your router and on the broker, so every node needs
   a different one. Left empty, it stays `pico-XXXXXX` (unique, but hard to recognise).

---

## MQTT output

Topic: `atmino/<hostname>/sensor_out`, published every second, e.g. `atmino/atmino-room1/sensor_out`.
The hostname is the one set on the configuration page. Characters other than letters, digits,
`-`, `_` and `.` are replaced with `_` in the topic. The USB console prints the topic at start-up:

```
[APP] Node 'atmino-room1': publishing on atmino/atmino-room1/sensor_out
```

Subscribe to all atminos with `atmino/+/sensor_out`:

```bash
mosquitto_sub -h <broker-ip> -t 'atmino/+/sensor_out' -v
```

> Earlier versions published on `atmino/sensor_out`, without the hostname. HORTIS accepts both.

```json
{"co2_ppm": 612.00, "humidity_pct": 48.21, "par": 812.40, "temperature_c": 21.37}
```

| Key | Unit | Sensor |
|---|---|---|
| `co2_ppm` | ppm | K30 |
| `temperature_c` | °C | SHT35 |
| `humidity_pct` | %RH | SHT35 |
| `par` | mV from the PAR sensor | Analog, GPIO 26 |

A failed or disconnected sensor is published as `null`. It recovers automatically when the sensor responds again.

---

## Reliability

- **Wi-Fi or broker outage:** the firmware reconnects automatically and resumes publishing.
- **Sensor failure:** the sensor's values become `null`; the others keep reporting.
- **Hangs:** an 8 s hardware watchdog reboots the Pico if the main loop ever stops. The USB console prints
  `[BOOT] Rebooted by watchdog` after such a reset.

The USB serial console also prints the JSON every second, which is handy for checking sensors without MQTT.
