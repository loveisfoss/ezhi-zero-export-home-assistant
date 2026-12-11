# Adjustable values (Number helpers)

Eleven Number helpers let you change the tuning of the automations from the Home Assistant dashboard, without editing any YAML.

| Entity | Name | My value | Range (step) | Unit | Used by |
|---|---|---|---|---|---|
| `input_number.ezhi_zero_export_target` | EZHI zero export target | 4 | 0 to 50 (1) | W | [`zero-export.yaml`](../automations/zero-export.yaml) |
| `input_number.ezhi_zero_export_band_min` | EZHI zero export band min | 0 | -50 to 50 (1) | W | `zero-export.yaml` |
| `input_number.ezhi_zero_export_band_max` | EZHI zero export band max | 8 | 0 to 100 (1) | W | `zero-export.yaml` |
| `input_number.ezhi_max_power_limit` | EZHI max power limit | 800 | 30 to 1200 (10) | W | `zero-export.yaml`, [`max-power-limit-clamp.yaml`](../automations/max-power-limit-clamp.yaml) |
| `input_number.ezhi_stable_output_power` | EZHI stable output power | 40 | 30 to 800 (5) | W | [`stable-output-on-selection.yaml`](../automations/stable-output-on-selection.yaml), [`stable-output-timed-check.yaml`](../automations/stable-output-timed-check.yaml) |
| `input_number.ezhi_low_battery_soc` | EZHI low battery SOC | 35 | 5 to 50 (1) | % | [`low-battery-mode.yaml`](../automations/low-battery-mode.yaml) |
| `input_number.ezhi_recovery_soc` | EZHI recovery SOC | 45 | 5 to 100 (1) | % | [`recovery.yaml`](../automations/recovery.yaml), [`connectivity-problem.yaml`](../automations/connectivity-problem.yaml) (message) |
| `input_number.ezhi_top_up_interval` | EZHI top-up interval | adjustable | 0 to 30 (1) | day(s) | [`top-up-start.yaml`](../automations/top-up-start.yaml) |
| `input_number.ezhi_grid_charge_power_to_89` | EZHI grid charge power to 89 | 800 | 0 to 1200 (10) | W | [`top-up-power.yaml`](../automations/top-up-power.yaml) |
| `input_number.ezhi_grid_charge_power_90_94` | EZHI grid charge power 90-94 | 300 | 0 to 1200 (10) | W | `top-up-power.yaml` |
| `input_number.ezhi_grid_charge_power_95_100` | EZHI grid charge power 95-100 | 150 | 0 to 1200 (10) | W | `top-up-power.yaml` |

The values are mine. The ranges are suggestions: adjust them to your hardware.

## Set the values after creating the helpers

The Home Assistant UI has no starting-value field when you create a Number helper, and a new helper starts at its **minimum** value. Set every value right after you create the helpers, before you switch the automations on. For example, an unset zero export target would be 0 W and an unset stable output power would be 30 W.

Ways to set a value:

- Settings > Devices & services > Helpers, click the helper and type or drag the value in the dialog that opens.
- Put the helpers on a dashboard (an Entities card works) and set them there. This is also where you change them later.
- Developer Tools > Actions: `input_number.set_value` with the entity and the value.

The `initial:` option of the YAML version is not used on purpose: it would reset the value to that number at every Home Assistant restart.

## Rules of thumb

- Keep the target inside the margin: band min <= target <= band max.
- An interval of 0 switches the automatic top-up off (you can still start one by hand with the top-up toggle). You can rename a helper afterwards, for example to "EZHI top-up interval (0 = off)": the entity ID stays the same.
- The grid charge powers are positive numbers. `top-up-power.yaml` sends them as negative setpoints, which charge the battery from the grid. The battery draws only what it can take, so they are upper limits. Your power limit entity must accept negative values (-1200 to 1200). Check the battery manual for the maximum charge current, also at low temperature: a lower value is gentler.
- The maximum power limit cannot be higher than the maximum of your power limit entity (check its `max` attribute in Developer Tools > States). Make sure the inverter, the battery's discharge rating and the circuit protection are rated for the value you set, and check your local rules. The automations only set the limit, they cannot make the hardware deliver it.
- The zero export loop works from the limit it last wrote, not from the measured output. If the inverter cannot deliver the full maximum, a sudden load drop can cause more export than with a lower maximum.
- Lowering the maximum power limit lowers the current power limit too, once the value has stayed unchanged for 10 seconds ([`max-power-limit-clamp.yaml`](../automations/max-power-limit-clamp.yaml)).
- Keep the recovery level above the low battery level, and the low battery level above the SoC where the inverter stops (see the README).
- A changed stable output power is applied within a minute by the timed check. The zero export values apply on the next grid meter reading.
- The season automation sets the low battery level, the recovery level, the maximum power limit and the grid charge start time when the season changes ([`ezhi-seasons.md`](ezhi-seasons.md)). A manual change lasts until the next season change.
- The 30 W minimum power limit is fixed in `zero-export.yaml`.

## Create them in the UI

Settings > Devices & services > Helpers > Create helper > Number. Use the name, range, step and unit from the table, and the display mode "Input field".

Create each helper with exactly the name from the table: Home Assistant builds the entity ID from the name when the helper is created, and the automations use these entity IDs. You can rename a helper afterwards, the entity ID stays the same.

## Or in `configuration.yaml`

```yaml
input_number:
  ezhi_zero_export_target:
    name: EZHI zero export target
    min: 0
    max: 50
    step: 1
    unit_of_measurement: W
    mode: box
  ezhi_zero_export_band_min:
    name: EZHI zero export band min
    min: -50
    max: 50
    step: 1
    unit_of_measurement: W
    mode: box
  ezhi_zero_export_band_max:
    name: EZHI zero export band max
    min: 0
    max: 100
    step: 1
    unit_of_measurement: W
    mode: box
  ezhi_max_power_limit:
    name: EZHI max power limit
    min: 30
    max: 1200
    step: 10
    unit_of_measurement: W
    mode: box
  ezhi_stable_output_power:
    name: EZHI stable output power
    min: 30
    max: 800
    step: 5
    unit_of_measurement: W
    mode: box
  ezhi_low_battery_soc:
    name: EZHI low battery SOC
    min: 5
    max: 50
    step: 1
    unit_of_measurement: "%"
    mode: box
  ezhi_recovery_soc:
    name: EZHI recovery SOC
    min: 5
    max: 100
    step: 1
    unit_of_measurement: "%"
    mode: box
  ezhi_top_up_interval:
    name: EZHI top-up interval
    min: 0
    max: 30
    step: 1
    unit_of_measurement: "day(s)"
    mode: box
  ezhi_grid_charge_power_to_89:
    name: EZHI grid charge power to 89
    min: 0
    max: 1200
    step: 10
    unit_of_measurement: W
    mode: box
  ezhi_grid_charge_power_90_94:
    name: EZHI grid charge power 90-94
    min: 0
    max: 1200
    step: 10
    unit_of_measurement: W
    mode: box
  ezhi_grid_charge_power_95_100:
    name: EZHI grid charge power 95-100
    min: 0
    max: 1200
    step: 10
    unit_of_measurement: W
    mode: box
```

The YAML version does not set the starting values either, so set them in the dashboard after the first start.
