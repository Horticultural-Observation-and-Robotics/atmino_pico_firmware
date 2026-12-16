# Changes

Versions follow [semantic versioning](https://semver.org/). The version is set in
`CMakeLists.txt` (`project(atmino VERSION ...)`).

## 1.0.0 (2026-12-16)

First numbered release.

**Changed (needs HORTIS with multi-node support)**
- MQTT topic is now `atmino/<hostname>/sensor_out` instead of `atmino/sensor_out`. `<hostname>` is
  the node's hostname from its configuration page (default `pico-xxxxxx`), so several atminos can
  share one broker and be told apart. Characters other than letters, digits, `-`, `_` and `.` are
  replaced with `_`. The topic is printed on the USB console at start-up.

**Added**
- Firmware version, set in `CMakeLists.txt`: printed at boot and stored in the `.uf2`
  (`picotool info`). The program version was previously the libraries' `0.2.0`.

**Included from earlier, unnumbered builds**
- SHT35 (temperature, humidity), SenseAir K30 (CO₂) and analog PAR readings, published as JSON every
  second; a failed sensor is `null` and recovers by itself.
- Wi-Fi and MQTT set up from a captive portal, with automatic reconnection
  (pico_captive_connect v0.2.0).
- 8 s hardware watchdog.

### Upgrading from an earlier build

1. Give each node a hostname that names its place (`atmino-room1`) on its configuration page
   (`http://<node ip>/`) before or after flashing; every node needs a different one.
2. Flash `atmino.uf2`. The Wi-Fi, MQTT and hostname settings are kept (they live in the last
   64 KB of flash, outside the firmware).
3. In HORTIS, the node appears in Settings → Plugins → Atmino → Nodes under its hostname. Its
   readings get that hostname as their device id; readings stored before keep `atmino`.

Other subscribers to `atmino/sensor_out` (Node-RED, Telegraf, scripts) must change to
`atmino/+/sensor_out`.
