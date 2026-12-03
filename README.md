# econet-esp

ESPHome config for reading the Rheem electric tank water heater locally
over its RJ11 diagnostics port (RS-485, 38400 baud), using the open-source
[esphome-econet](https://github.com/esphome-econet/esphome-econet) package.
Unlike the EcoNet cloud API (pyeconet), this exposes the real upper/lower tank
temperatures, plus heating element state and runtimes, power, and hot water %.

## Hardware

- M5Stack **AtomS3 Lite** (C124) stacked on an **ATOMIC RS485 Base** (A131).
  The base routes AtomS3 TX→GPIO6, RX→GPIO5 (set in `waterheater.yaml`).
- An RJ11/RJ12 6P cable with one end cut off, wired to the base's screw terminals:

  | RJ pin | Base terminal |
  |---|---|
  | 3 | A |
  | 4 | B |
  | 5 | GND |
  | 1, 2, 6 | — |
  | — | 12V: leave empty (power from USB-C) |

  Go by pin position, not wire color (colors differ between cables and can be
  reversed from one end to the other). Clip down, contacts up, cable toward
  you: pin 1 is on the left. Check each wire with a multimeter. The commonly
  published pin 3 → B / pin 4 → A gave no data with this cable and splice; it worked with
  them swapped as in the table above.
- Powered by a USB-C 5 V supply. Turn off the heater's breaker before opening
  any access cover.

## Flash

```bash
uv tool install esphome
cp secrets.yaml.example secrets.yaml   # fill in WiFi
esphome run waterheater.yaml           # first time: USB-C, pick /dev/cu.usbmodem…
```

If no USB port appears, hold the AtomS3's side button ~2 s until the green LED
lights (download mode), then retry. Later updates go over WiFi.

Status page: http://rheem-water-heater.local. `esphome logs waterheater.yaml`
streams the logs.

## Not Home Assistant

esphome-econet's base enables ESPHome's native API for Home Assistant. Nothing
connects to it here, so `api: reboot_timeout: 0s` stops the default
reboot-every-15-min.

Instead, the ESP POSTs every entity to sensors-backend-fastapi itself, every
`post_interval` (60s), to `${api_url}/waterheaters/${name}/log`
(`water_heater_logs`). It waits until the heater has reported once. Values not
known yet are left out of the JSON and stored as null. The backend skips
readings that haven't changed (wifi_rssi_dbm is ignored for that check) and
rounds float noise to each column's scale. `esphome logs` shows
`Posted to sensors-api: HTTP 200` for each post.

The JSON keys must match `WaterHeaterLogRequest` in
sensors-backend-fastapi/app/schemas/waterheater.py.
