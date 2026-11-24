Documentation for the [Lynk & Co Home Assistant integration](https://github.com/b12e/ha_lynkco_2025). Installation and setup are in the [README](https://github.com/b12e/ha_lynkco_2025#readme); this wiki lists what the integration exposes per car model.

## Per model

Pick the page for your car. Each page lists every sensor, entity and action with its status on that model.

| Page | Model code | Guide types |
|---|---|---|
| [[Lynk & Co 01 (2025 Facelift)]] | `CX11_A3` | `CX11_CORE`, `CX11_MORE` (2025), `CX11_2026_CORE`, `CX11_2026_MORE` (2026) |
| [[Lynk & Co 02]] | `E335` | `E335_CORE`, `E335_MORE` (2025), `E335_2027_CORE`, `E335_2027_MORE` (2027) |
| [[Lynk & Co 08]] | `DX11` | `DX11_CORE`, `DX11_MORE` |
| [[Lynk & Co 01 (2021‐2024)]] | `CX11_A1` | `CX11_2021_HEV`, `CX11_2021_PHEV`, `CX11_2022`, `CX11_2023` |

Your car's model code and guide type are shown on its device page in Home Assistant (Settings → Devices & services → Lynk & Co → your car) and in the diagnostics download. From 2026.12.0 the device page also shows the car's software version (LynkOS) as Firmware, when the car reports it. The complete list of guide types Lynk & Co knows is public: https://gw.api.lynkco.biz/mobile-app/car-guide/v1/api/v1/guide/types

### How a feature gets its status

- **Detected from the API**: whether the car has a fuel tank, which heater zones exist, whether the glovebox can be locked, whether the fuel and charge flaps report a state, whether flashing or honking is allowed right now. These need no configuration and apply to every model.
- **Declared per model**: whether a remote *action* actually does something on a given car. The API accepts most commands for every car, so this is tracked in a small JSON file per model inside the integration (`custom_components/lynkco/models/`). Actions that are not confirmed on a model are disabled: the entity is not created and the action returns an error explaining why.
- **Unknown model**: a car whose model code and guide type have no file yet only gets the actions that work on every tested model (lock/unlock, flash lights, honk horn, start/stop climate), plus a notice under Settings → Repairs linking to the model report form.

### Status legend used on the model pages

| Symbol | Meaning |
|---|---|
| ✅ | Confirmed working on this model |
| t.b.c. | Enabled, but not yet confirmed by an owner |
| 🚫 | Disabled by the integration on this model until an owner confirms it works |
| ❌ | The car does not have this feature |

### Help confirm a feature

Test the action from Developer tools → Actions, then open a [model report](https://github.com/b12e/ha_lynkco_2025/issues/new?template=model_report.yml) and attach the diagnostics file (device page → ⋮ → Download diagnostics; it is redacted). Confirmed actions are enabled in the next release and the page here is updated.

## Other pages

- [[FAQ]]
