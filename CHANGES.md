# Changes

Versions follow [semantic versioning](https://semver.org/). The version is set in
`CMakeLists.txt` (`project(atmino VERSION ...)`).

## 1.0.1 (2026-12-16)

The firmware works exactly as 1.0.0: same MQTT topics, payload and commands. Nodes on 1.0.0 don't
need updating.

**Added**
- Releases with ready-to-flash files: GitHub Actions builds the firmware for the Pico 2 W and the
  Pico W and attaches `atmino-<version>-pico2_w.uf2` and `atmino-<version>-pico_w.uf2` (and the `.elf`
  files, and `SHA256SUMS`) to each release.
- README: installing from a release, and building from source without a GitHub SSH key.
  `RELEASING.md` for maintainers.

**Changed**
- Built with a fixed Pico SDK release, 2.3.1. Earlier builds used whatever the SDK's `master`
  branch was at the time.

## 1.0.0 (2026-12-16)

**Changed (needs HORTIS with multi-node support)**
- MQTT topic is now `atmino/<hostname>/sensor_out` instead of `atmino/sensor_out`. `<hostname>` is
  the node's hostname from its configuration page (default `pico-xxxxxx`), so several atminos can
  share one broker and be told apart. Characters other than letters, digits, `-`, `_` and `.` are
  replaced with `_`. The topic is printed on the USB console at start-up.

**Added**
- Firmware version, set in `CMakeLists.txt`: printed at boot and stored in the `.uf2`
  (`picotool info`). Before, the program version in the `.uf2` was the libraries' `0.2.0`.

### Upgrading from 0.2.0

1. Give each node a hostname that names its place (`atmino-room1`) on its configuration page
   (`http://<node ip>/`) before or after flashing; every node needs a different one.
2. Flash the `.uf2` for your board (see the README). The Wi-Fi, MQTT and hostname settings are kept (they live in the last
   64 KB of flash, outside the firmware).
3. In HORTIS, the node appears in Settings → Plugins → Atmino → Nodes under its hostname. Its
   readings get that hostname as their device id; readings stored before keep `atmino`.

Other subscribers to `atmino/sensor_out` (Node-RED, Telegraf, scripts) must change to
`atmino/+/sensor_out`.

## 0.2.0 (2026-12-04)

The last version that publishes on `atmino/sensor_out` (one node per broker).

- SHT35 (temperature, humidity), SenseAir K30 (CO₂) and analog PAR readings, published as JSON every
  second; a failed sensor is `null` and recovers by itself.
- Wi-Fi and MQTT set up from a captive portal, with automatic reconnection; libraries pinned to
  pico_captive_connect v0.2.0 and pico_common_sensors_lib v0.2.0.
- 8 s hardware watchdog.
