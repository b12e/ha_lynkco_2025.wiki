The Lynk & Co 08, plug-in hybrid.

| | |
|---|---|
| Model code | `DX11` |
| Guide types | `DX11_CORE` (Core), `DX11_MORE` (More) |
| Propulsion | PHEV |
| Device name in Home Assistant | "Lynk & Co 08 Core" or "Lynk & Co 08 More" |

All sensors and actions are enabled on this model; several actions still await confirmation by an owner. See the [[Home]] page for the status legend.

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
| Entity | Description | Unit |
|---|---|---|
| Average fuel consumption | Average fuel consumption | L/100km |
| Fuel level | Remaining fuel in liters (capacity × percentage) | L |
| Fuel percentage | Remaining fuel | % |
| Fuel range | Remaining fuel range | km |
| Fuel type | Fuel type | - |
| Tank capacity | Fuel tank capacity | L |

### Climate
| Entity | Description | Unit | Availability |
|---|---|---|---|
| Climate status | HVAC state | - | All |
| Climate engine status | Whether the engine runs for the climate. While the climate is active: `started` / `not_started`. While it is off: `will_start` / `will_not_start`, the car's forecast for the next start. Unknown while the car is driven (new in 2026.12.0) | - | All |
| Interior temperature | Current cabin temperature | °C | All |
| Target temperature | HVAC target temperature | °C | All |
| Front left seat heater | Heater status (active/inactive/disabled) | - | All |
| Front right seat heater | Heater status | - | All |
| Windshield heater | Heater status | - | All |
| Steering wheel heater | Heater status | - | More only (detected from the API) |
| Rear left seat heater | Heater status | - | More only (detected from the API) |
| Rear center seat heater | Heater status | - | More only (detected from the API) |
| Rear right seat heater | Heater status | - | More only (detected from the API) |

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
| Last updated (fuel) | Timestamp of last fuel state update from vehicle (diagnostic, disabled by default) | - |
| Last updated (location) | Timestamp of last location update from vehicle (diagnostic, disabled by default) | - |
| Software version | The car's LynkOS version, also shown as Firmware on the device page (diagnostic, disabled by default; only when the car reports it; new in 2026.12.0) | - |

## Binary sensors
| Entity | Device class | Notes |
|---|---|---|
| Doors | door | On when any door is open; attributes `front_left`, `front_right`, `rear_left`, `rear_right` (`open` / `closed` / `unknown`) |
| Windows | window | On when any window is open; same four attributes |
| Sunroof | window | |
| Hood | door | |
| Trunk | door | |
| Fuel flap | door | New in 2026.12.0 |
| Charge flap | door | New in 2026.12.0 |
| Car running | running | |

## Other entities
| Entity | Type | Description | Status |
|---|---|---|---|
| Location | device tracker | GPS position of the car | ✅ |
| Door lock | lock | Lock / unlock the doors | ✅ |
| Glovebox | lock | Lock (requires a 4-digit PIN) / unlock the glovebox | t.b.c. |
| Charging | switch | Start / stop charging; on when the car reports it is charging | ✅ |
| Charge limit | number | Slider to set the charge limit, with the range the car reports (new in 2026.12.0) | t.b.c. |
| Climate | climate | Turn air conditioning on/off and set the target temperature (16-28 °C). Starting the climate can start the engine to heat or cool the cabin. Reads as off while the car blocks it (unlocked, being driven, ...) | t.b.c. |
| Refresh data | button | Force an immediate refresh of all sensors | ✅ |
| Update location | button | Ask the car to report a fresh position | t.b.c. |
| Ventilate | button | Open all windows slightly to ventilate, like `lynkco.start_ventilate` (new in 2026.12.0) | t.b.c. |
| Close windows | button | Close all windows, which also ends ventilation, like `lynkco.close_windows` (new in 2026.12.0) | t.b.c. |

## Actions

All actions accept an optional `vin` parameter; with one car configured it is detected automatically.

| Action | Description | Parameters | Status |
|---|---|---|---|
| `lynkco.refresh` | Force-refresh all sensors now | | ✅ |
| `lynkco.request_location` | Ask the car to report a fresh position | | t.b.c. |
| `lynkco.lock_door` | Lock the doors | | ✅ |
| `lynkco.unlock_door` | Unlock the doors | | ✅ |
| `lynkco.flash_lights` | Flash the lights | | t.b.c. |
| `lynkco.honk_horn` | Honk the horn | | t.b.c. |
| `lynkco.open_sunroof` | Open the sunroof | | t.b.c. |
| `lynkco.close_sunroof` | Close the sunroof | | t.b.c. |
| `lynkco.set_charge_limit` | Set the charge limit | `percent` (50-100) | t.b.c. |
| `lynkco.start_charging` | Start charging | | ✅ |
| `lynkco.stop_charging` | Stop charging | | ✅ |
| `lynkco.start_conditioning` | Start air conditioning | `temp` (16-28, °C) | t.b.c. |
| `lynkco.stop_conditioning` | Stop air conditioning | | t.b.c. |
| `lynkco.start_ventilate` | Open all windows slightly to ventilate | | t.b.c. |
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
| `rear_left_seat` | ❌ | ✅ |
| `rear_right_seat` | ❌ | ✅ |
| `steering_wheel` | ❌ | ✅ |
| `defrost` | ✅ | ✅ |

## Notes
- Most actions only work while the car is locked and the key is not inside the vehicle.
- `lynkco.start_ventilate` is refused while the car is already ventilating. `lynkco.close_windows` is always sent, whatever the car last reported.
- Please confirm the t.b.c. entries through a [model report](https://github.com/b12e/ha_lynkco_2025/issues/new?template=model_report.yml) once you have tested them.
