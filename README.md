# HamForest weather data

Live readings from the HamForest weather station, used by
[hamforest.com/weather.html](https://hamforest.com/weather.html).

`weather.json` is replaced every 5 minutes by a Raspberry Pi at home, which
reads an ESP32-C3 + DHT11 sensor on the local network. This repo is
force-pushed as a single commit, so there is no history here.

Fields: `updated` / `last_seen` (Unix time), `online`, `now` (`t` deg C, `h` %),
`history` (`[time, t, h]` every 10 min, last 7 days), `bands`
(HF conditions by N0NBH, hamqsl.com).
