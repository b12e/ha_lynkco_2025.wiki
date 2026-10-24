The original Lynk & Co 01 (model years 2021 to 2024, hybrid and plug-in hybrid). It runs on a different vehicle platform than the 2025 cars, but [owners report](https://github.com/b12e/ha_lynkco_2025/issues/33) that the same API serves it.

| | |
|---|---|
| Model code | `CX11_A1` |
| Guide types | `CX11_2021_HEV`, `CX11_2021_PHEV`, `CX11_2022`, `CX11_2023` |
| Propulsion | HEV (2021) or PHEV |
| Device name in Home Assistant | "Lynk & Co 01 HEV (2021)", "Lynk & Co 01 PHEV (2021)", "Lynk & Co 01 (2022)", "Lynk & Co 01 (2023)" |

On this model the integration exposes every sensor the API returns data for, plus the actions owners have confirmed. Everything else is disabled (🚫) until someone confirms it works: the entity is not created and calling the action returns an error. See the [[Home]] page for the status legend, and [Hass-Lynk-Co](https://github.com/Donkie/Hass-Lynk-Co) as an alternative integration for these cars.

> The model code for pre-2025 cars has not been confirmed by an owner yet; the integration relies on the guide type (model year) first. If your device page shows a different code, please open a [model report](https://github.com/b12e/ha_lynkco_2025/issues/new?template=model_report.yml).

## Sensors

All sensors below are created; whether they carry a value depends on what your car reports. Owners noted that some values update roughly every 15 minutes and others rarely, because the car only sends data to Lynk & Co on its own schedule. The "Last updated" diagnostic sensors show when the car last reported.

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
| Fuel level | Remaining fuel | % |
| Fuel level (liters) | Remaining fuel in liters (capacity × percentage) | L |
| Fuel range | Remaining fuel range | km |
| Fuel type | Fuel type | - |
| Tank capacity | Fuel tank capacity | L |

### Climate
| Entity | Description | Unit | Availability |
|---|---|---|---|
| Climate status | HVAC state | - | All |
| Interior temperature | Current cabin temperature | °C | All |
| Target temperature | HVAC target temperature | °C | All |
| Front left seat heater | Heater status (active/inactive/disabled) | - | If reported by the API |
| Front right seat heater | Heater status | - | If reported by the API |
| Windshield heater | Heater status | - | If reported by the API |
| Steering wheel heater | Heater status | - | If reported by the API (few 2023 cars) |

### Other
| Entity | Description | Unit |
|---|---|---|
| Address | Last known address | - |
| Central lock | Lock state (locked/unlocked) | - |
| Odometer | Total distance driven | km |
| Last updated | Timestamp of last API data fetch (diagnostic, disabled by default) | - |
| Last updated (climate) | Timestamp of last climate state update from vehicle (diagnostic, disabled by default) | - |
| Last updated (fuel) | Timestamp of last fuel state update from vehicle (diagnostic, disabled by default) | - |
| Last updated (location) | Timestamp of last location update from vehicle (diagnostic, disabled by default) | - |

## Binary sensors
| Entity | Device class | Status | Notes |
|---|---|---|---|
| Doors | door | ✅ | On when any door is open; attributes `front_left`, `front_right`, `rear_left`, `rear_right` (`open` / `closed` / `unknown`) |
| Windows | window | ✅ | On when any window is open; same four attributes |
| Hood | door | ✅ | |
| Trunk | door | ✅ | |
| Car running | running | ✅ | |
| Sunroof | window | 🚫 | Not created until an owner confirms the API reports it correctly |

## Other entities
| Entity | Type | Description | Status |
|---|---|---|---|
| Location | device tracker | GPS position of the car | ✅ |
| Door lock | lock | Lock / unlock the doors | ✅ |
| Climate | climate | Turn air conditioning on/off and set the target temperature. Owners report it starts after a short delay and uses the temperature last set in the car | ✅ |
| Refresh data | button | Force an immediate refresh of all sensors (from the Lynk & Co servers, not from the car) | ✅ |
| Glovebox | lock | | 🚫 |
| Charging | switch | | 🚫 |
| Update location | button | | 🚫 |

## Actions

All actions accept an optional `vin` parameter; with one car configured it is detected automatically.

| Action | Description | Parameters | Status |
|---|---|---|---|
| `lynkco.refresh` | Force-refresh all sensors now | | ✅ |
| `lynkco.lock_door` | Lock the doors | | ✅ |
| `lynkco.unlock_door` | Unlock the doors | | ✅ |
| `lynkco.flash_lights` | Flash the lights | | ✅ |
| `lynkco.honk_horn` | Honk the horn | | ✅ |
| `lynkco.start_conditioning` | Start air conditioning | `temp` (16-28, °C) | ✅ |
| `lynkco.stop_conditioning` | Stop air conditioning | | ✅ |
| `lynkco.request_location` | Ask the car to report a fresh position | | 🚫 |
| `lynkco.open_sunroof` | Open the sunroof | | 🚫 |
| `lynkco.close_sunroof` | Close the sunroof | | 🚫 |
| `lynkco.set_charge_limit` | Set the charge limit | `percent` (50-100) | 🚫 |
| `lynkco.start_charging` | Start charging | | 🚫 |
| `lynkco.stop_charging` | Stop charging | | 🚫 |
| `lynkco.start_ventilate` | Open all windows slightly to ventilate | | 🚫 |
| `lynkco.stop_ventilate` | Close the ventilation windows | | 🚫 |
| `lynkco.start_heaters` | Start heaters | `heaters` (list of zones) | 🚫 |
| `lynkco.stop_heaters` | Stop heaters | `heaters` (list of zones) | 🚫 |
| `lynkco.lock_glovebox` | Lock the glovebox | `pin` (4 digits) | 🚫 |
| `lynkco.unlock_glovebox` | Unlock the glovebox | | 🚫 |

## Help confirm a feature

The 🚫 entries only need one owner to confirm them. Disabled actions cannot be called through the integration, so test them with the official app first; if the car reacts there, open a [model report](https://github.com/b12e/ha_lynkco_2025/issues/new?template=model_report.yml) with your diagnostics file (device page → ⋮ → Download diagnostics, redacted) and say which actions you want enabled. They are switched on in a pre-release for you to verify, then released for everyone.

## Notes
- `lynkco.refresh` refreshes from the Lynk & Co servers; it does not make the car send newer data. The "last updated" timestamps show when the car last reported.
- Most actions only work while the car is locked and the key is not inside the vehicle.
