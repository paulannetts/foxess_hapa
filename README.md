# FoxESS HAPA

A Home Assistant custom component for FoxESS inverters using the FoxESS Cloud API.

## Features

- Real-time monitoring of your FoxESS solar/battery system
- 45+ sensors covering power, energy, temperatures, and status
- Control battery work mode and minimum SoC settings
- Uses the official FoxESS Cloud API (v1/v2)

## Installation

### Marketplace (Recommended)

HACS has been rebranded as the Marketplace and is built into Home Assistant
from 2026.11. See the announcement,
[HACS is now the Home Assistant Marketplace](https://frenck.dev/hacs-is-now-the-home-assistant-marketplace/).

As an administrator:

1. Go to Settings > Marketplace (on first use, accept the warning)
2. Click "Add from link"
3. Enter `https://github.com/paulannetts/foxess_hapa` and click "Add",
   connecting your GitHub account if asked
4. Open "FoxESS HAPA" from the list, click "Install", then "Install" again to confirm
5. Restart Home Assistant if prompted

#### Home Assistant older than 2026.11

1. Open HACS in Home Assistant
2. Click the menu (three dots) and select "Custom repositories"
3. Add `https://github.com/paulannetts/foxess_hapa` with category "Integration"
4. Click "Add", then find "FoxESS HAPA" and click "Download"
5. Restart Home Assistant

### Manual Installation

1. Copy the `custom_components/foxess_hapa` folder to your Home Assistant `config/custom_components/` directory
2. Restart Home Assistant

## Configuration

1. Go to Settings > Devices & Services > Add Integration
2. Search for "FoxESS HAPA"
3. Enter your device serial number and API key from [FoxESS Cloud](https://www.foxesscloud.com/)

## Available Entities

### Sensors (45)

**Power Metrics:**
- PV Power, Generation Power
- Battery Power, Charge Power, Discharge Power
- Grid Power, Grid Consumption Power, Feed-in Power
- Load Power

**PV Strings (PV1-4):**
- Voltage, Current, Power for each string

**EPS (Emergency Power Supply):**
- EPS Power, R-phase Current, Voltage, Power

**Grid Phase:**
- R Current, R Voltage, Frequency, R Power

**Temperature:**
- Ambient, Inverter, Battery

**Battery:**
- SoC, Voltage, Current
- Inverter Battery Voltage, Current, Power

**Energy Totals (kWh):**
- Total Generation, PV Energy Total
- Grid Consumption Total, Feed-in Total, Loads Total
- Charge Energy Total, Discharge Energy Total
- Battery Throughput, Residual Energy

**Status:**
- Running State, Battery Status, Fault Info

### Binary Sensors (4)

- Has Battery
- Battery Charging
- Battery Discharging
- Grid Exporting

### Controls

- **Work Mode** (Select): SelfUse, ForceCharge, ForceDischarge, Backup, FeedInFirst
- **Target SoC** (Number): 10-100%. Sets `minSocOnGrid` and `fdSoc` together on
  the current schedule slot in one API call: the floor for SelfUse/ForceDischarge
  and the charge target for ForceCharge.
- **Force Charge/Discharge Power** (Number): range reported by the device

Controls act on the schedule period covering the current time. See
[CHANGELOG.md](CHANGELOG.md) for entity and attribute renames between releases.

### Services

All services target the inverter as a device. Each call is a single scheduler
write, so every field given lands together.

- **`foxess_hapa.set_current_period`** - update the period covering the current
  time (the one the controls above act on). Fields: `work_mode`, `target_soc`,
  `min_soc`, `max_soc`, `fd_soc`, `fd_pwr`, all optional.
- **`foxess_hapa.set_slot`** - update one period by its index among the active
  periods; also accepts `start_time`, `end_time` and `enabled`.
- **`foxess_hapa.set_schedule`** - replace the whole schedule with 1-8 periods.

`target_soc` sets `min_soc` and `fd_soc` to the same value and cannot be
combined with either. Example - force charge to 80% right now:

```yaml
action: foxess_hapa.set_current_period
target:
  device_id: <your inverter>
data:
  work_mode: ForceCharge
  target_soc: 80
```

## API Rate Limits

FoxESS Cloud allows 1,440 API calls per day. This integration polls every 5 minutes, making 2 API calls per poll (device detail + real-time data), plus scheduler calls for battery-equipped devices (~576-864 calls/day), well within limits.

## Development

```bash
# Install dependencies
scripts/setup

# Run Home Assistant with the integration
scripts/develop

# Lint and format code
scripts/lint
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT License - see [LICENSE](LICENSE) file.
