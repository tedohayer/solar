# 🌅 solar

Quick terminal readout of solar production and home consumption from a local
Enphase IQ Gateway (Envoy). Python 3 standard library only, no dependencies.

```
$ solar
☀ 1.86 kW solar · 0.40 kW home · grid 1.46 kW exporting · 2.30 kWh today

$ solar --full    # now / today / 7-day / lifetime, per-panel table, grid & gateway info
$ solar --json    # everything as JSON
```

## Setup

1. Put the script on your PATH:
   ```sh
   ln -s "$PWD/solar" ~/.local/bin/solar
   ```
2. Save a gateway access token (get one at https://entrez.enphaseenergy.com):
   ```sh
   mkdir -p ~/.config/enphase
   pbpaste > ~/.config/enphase/token   # or paste it in with an editor
   chmod 600 ~/.config/enphase/token
   ```
   Or set `ENVOY_TOKEN` instead.
3. If the gateway isn't reachable as `envoy.local`, set `ENVOY_HOST` to its IP.
4. Optional: to show panel temperatures in °F, create
   `~/.config/enphase/config.json` with `{"temp_unit": "F"}`. The
   `--fahrenheit` / `--celsius` flags (`-f` / `-c`) override it per run.

The machine has to be able to reach the gateway, so it needs to be on the same
network (or connected over a VPN).

## Notes

- **Home consumption** is calculated as solar + net grid flow. This gateway's
  consumption CT measures net flow at the grid, and its "total-consumption"
  report is a copy of the net one.
- **Today's consumption and grid totals** are counted from the first run each
  day; the script saves the starting meter readings in
  `~/.local/state/enphase/baseline.json`. For midnight-to-midnight numbers,
  run it once just after midnight, e.g. with cron: `1 0 * * * ~/.local/bin/solar >/dev/null`.
- **Produced today** comes from the inverters and lags the meter by up to ~15 min.
- **Panel data** comes from one ~30 KB request by default. With `--batch` (or
  `"batch": true` in the config) it's fetched one panel per request
  (`/ivp/pdm/device_data?eid=…`) instead: slower, but easier on a gateway that
  times out. If that doesn't work, it falls back to the single request.
  `--no-batch` overrides the config.
- Plain `solar` uses a 3 s timeout and prints one line even if the gateway is
  down, so it's safe to run from a shell startup file.
