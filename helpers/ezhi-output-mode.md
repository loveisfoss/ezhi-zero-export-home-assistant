# Helper: `input_select.ezhi_output_mode`

Dropdown that selects the mode. All automations in this repo depend on it.

| Setting | Value |
|---|---|
| Type | Dropdown (`input_select`) |
| Name | EZHI output mode |
| Entity ID | `input_select.ezhi_output_mode` |
| Options | `Zero export`, `Stable output (auto)`, `Stable output (permanent)`, `No output` |

Option names must match exactly (case, spaces and brackets), because the automations compare against them.

## Modes

| Mode | Behavior |
|---|---|
| `Zero export` | The control loop keeps grid import at about the target (4 W by default) |
| `Stable output (auto)` | Fixed output (the stable output power, 40 W by default). Set by the automations on low battery or connectivity problems, and during a soft top-up. The recovery automation may switch back to `Zero export`, except during a top-up |
| `Stable output (permanent)` | Fixed output (the stable output power, 40 W by default). Select it yourself: no automation changes the mode until you do |
| `No output` | The power limit is set to 0 W and re-applied every minute. Set automatically when local mode is switched off and during a hard top-up, or select it yourself: no automation switches out of it, except `top-up-finish.yaml` at the end of a top-up |

The top-up is not a mode: it is the toggle [`input_boolean.ezhi_top_up`](ezhi-top-up.md). While it is on, the mode is `No output` for a hard top-up and `Stable output (auto)` for a soft one, and `top-up-power.yaml` writes the setpoint (also the negative one when grid charging).

`No output` needs a power limit entity that accepts 0. Check the `min` attribute of the entity in Developer Tools > States.

## Create it in the UI

Settings > Devices & services > Helpers > Create helper > Dropdown.

If you are renaming an existing helper or option, first set the dropdown to `Zero export`, so the current state is not left on a name that no longer exists. After renaming the entity ID, check that every automation uses the new one.

## Or in `configuration.yaml`

```yaml
input_select:
  ezhi_output_mode:
    name: EZHI output mode
    options:
      - Zero export
      - Stable output (auto)
      - Stable output (permanent)
      - No output
    icon: mdi:solar-power
```
