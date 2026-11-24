The Lynk & Co 02, battery electric, model years 2025 and 2027.

| | |
|---|---|
| Model code | `E335` |
| Guide types | `E335_CORE`, `E335_MORE` (model year 2025), `E335_2027_CORE`, `E335_2027_MORE` (model year 2027) |
| Propulsion | BEV |
| Device name in Home Assistant | "Lynk & Co 02 Core (2025)", "Lynk & Co 02 More (2025)", "Lynk & Co 02 Core (2027)" or "Lynk & Co 02 More (2027)" |

The model year 2027 car is not tested yet; it gets the same features as the 2025 car until an owner reports otherwise.

See the [[Home]] page for the status legend.

## Sensors

### Battery
| Entity | Description | Unit |
|---|---|---|
| Average electric consumption | Average electric consumption | kWh/100km |
| Battery capacity | Total battery capacity | kWh |
| Battery energy | Current energy in battery (capacity × SoC) | kWh |
| Battery level | State of charge | % |
| Charge limit | Configured charge limit | % |
| Charging speed | Current charging power | kW |
| Charging status | Current charging state (charging, fully_charged, ...) | - |
| Charging time remaining | Time until fully charged | min |
| Electric range | Remaining electric range | km |

### Fuel
The 02 is electric; the API reports no fuel state and no fuel sensors are created.

### Climate
| Entity | Description | Unit | Availability |
|---|---|---|---|
| Climate status | HVAC state | - | All |
| Interior temperature | Current cabin temperature | °C | All |
| Target temperature | HVAC target temperature | °C | All |
| Front left seat heater | Heater status (active/inactive/disabled) | - | All |
| Front right seat heater | Heater status | - | All |
| Windshield heater | Heater status | - | All |
| Steering wheel heater | Heater status | - | More only (detected from the API) |

The 02 has no engine, so the Climate engine status sensor is not created.

### Other
| Entity | Description | Unit |
|---|---|---|
| Address | Last known address | - |
| Central lock | Lock state (locked/unlocked) | - |
| Odometer | Total distance driven | km |
| Last updated | Timestamp of last API data fetch (diagnostic, disabled by default) | - |
| Last updated (charging) | Timestamp of last charging state update from vehicle (diagnostic, disabled by default; new in 2026.12.0) | - |
| Last updated (climate) | Timestamp of last climate state update from vehicle (diagnostic, disabled by default) | - |
| Last updated (doors) | Timestamp of last doors and windows update from vehicle (diagnostic, disabled by default; new in 2026.12.0) | - |
| Last updated (location) | Timestamp of last location update from vehicle (diagnostic, disabled by default) | - |
| Software version | The car's LynkOS version, also shown as Firmware on the device page (diagnostic, disabled by default; only when the car reports it; new in 2026.12.0) | - |

## Binary sensors
| Entity | Device class | Notes |
|---|---|---|
| Doors | door | On when any door is open; attributes `front_left`, `front_right`, `rear_left`, `rear_right` (`open` / `closed` / `unknown`) |
| Windows | window | On when any window is open; same four attributes |
| Hood | door | |
| Trunk | door | |
| Charge flap | door | New in 2026.12.0; created when the car reports a state (not yet confirmed on the 02) |
| Car running | running | |

The 02 has no opening sunroof and no fuel tank, so there is no sunroof sensor and no fuel flap sensor.

## Other entities
| Entity | Type | Description | Status |
|---|---|---|---|
| Location | device tracker | GPS position of the car | ✅ |
| Door lock | lock | Lock / unlock the doors | ✅ |
| Glovebox | lock | Lock (requires a 4-digit PIN) / unlock the glovebox | t.b.c. |
| Charging | switch | Start / stop charging; on when the car reports it is charging | ✅ |
| Charge limit | number | Slider to set the charge limit, with the range the car reports (new in 2026.12.0) | ✅ |
| Climate | climate | Turn air conditioning on/off and set the target temperature (16-28 °C). Reads as off while the car blocks it (unlocked, being driven, ...) | ✅ |
| Refresh data | button | Force an immediate refresh of all sensors | ✅ |
| Update location | button | Ask the car to report a fresh position | t.b.c. |
| Ventilate | button | Open all windows slightly to ventilate, like `lynkco.start_ventilate` (new in 2026.12.0) | ✅ |
| Close windows | button | Close all windows, which also ends ventilation, like `lynkco.close_windows` (new in 2026.12.0) | t.b.c. |

## Actions

All actions accept an optional `vin` parameter; with one car configured it is detected automatically.

| Action | Description | Parameters | Status |
|---|---|---|---|
| `lynkco.refresh` | Force-refresh all sensors now | | ✅ |
| `lynkco.request_location` | Ask the car to report a fresh position | | t.b.c. |
| `lynkco.lock_door` | Lock the doors | | ✅ |
| `lynkco.unlock_door` | Unlock the doors | | ✅ |
| `lynkco.flash_lights` | Flash the lights | | ✅ |
| `lynkco.honk_horn` | Honk the horn | | ✅ |
| `lynkco.open_sunroof` | Open the sunroof | | ❌ |
| `lynkco.close_sunroof` | Close the sunroof | | ❌ |
| `lynkco.set_charge_limit` | Set the charge limit | `percent` (50-100) | ✅ |
| `lynkco.start_charging` | Start charging | | ✅ |
| `lynkco.stop_charging` | Stop charging | | ✅ |
| `lynkco.start_conditioning` | Start air conditioning | `temp` (16-28, °C) | ✅ |
| `lynkco.stop_conditioning` | Stop air conditioning | | ✅ |
| `lynkco.start_ventilate` | Open all windows slightly to ventilate | | ✅ |
| `lynkco.close_windows` | Close all windows; this is also how ventilation is ended. Replaces `lynkco.stop_ventilate` from 2026.12.0 | | t.b.c. |
| `lynkco.start_heaters` | Start heaters | `heaters` (list of zones, see below) | t.b.c. |
| `lynkco.stop_heaters` | Stop heaters | `heaters` (list of zones) | t.b.c. |
| `lynkco.lock_glovebox` | Lock the glovebox | `pin` (4 digits) | t.b.c. |
| `lynkco.unlock_glovebox` | Unlock the glovebox | | t.b.c. |

### Heater zones
Heaters require the climate system to be active first (`start_conditioning` before `start_heaters`).

| Zone | Core | More |
|---|---|---|
| `front_left_seat` | ✅ | ✅ |
| `front_right_seat` | ✅ | ✅ |
| `steering_wheel` | ❌ | ✅ |
| `defrost` | ✅ | ✅ |
| `rear_left_seat` | ❌ | ❌ |
| `rear_right_seat` | ❌ | ❌ |

## Notes
- Most actions only work while the car is locked and the key is not inside the vehicle.
- `lynkco.start_ventilate` is refused while the car is already ventilating. `lynkco.close_windows` is always sent, whatever the car last reported.
- Please confirm the t.b.c. entries through a [model report](https://github.com/b12e/ha_lynkco_2025/issues/new?template=model_report.yml) once you have tested them.
