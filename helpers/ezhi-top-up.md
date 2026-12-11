# Helpers for top-up

The [weekly top-up charge](../README.md#weekly-top-up-charge) uses five helpers of its own, plus number helpers for the interval and the grid charge powers.

| Helper | Type | Name | Entity ID |
|---|---|---|---|
| Top-up | Toggle | EZHI top-up | `input_boolean.ezhi_top_up` |
| Hard top-up | Toggle | EZHI hard top-up | `input_boolean.ezhi_hard_top_up` |
| Top-up grid charge | Toggle | EZHI top-up grid charge | `input_boolean.ezhi_top_up_grid_charge` |
| Last full charge | Date and time | EZHI last full charge | `input_datetime.ezhi_last_full_charge` |
| Grid charge start | Time only | EZHI top-up grid charge start | `input_datetime.ezhi_top_up_grid_charge_start` |

The interval and the grid charge powers are number helpers in [`ezhi-adjustable-values.md`](ezhi-adjustable-values.md): `input_number.ezhi_top_up_interval` and `input_number.ezhi_grid_charge_power_to_89`, `..._90_94` and `..._95_100`.

## What they do

- **`input_boolean.ezhi_top_up`** is on while a top-up is in progress. [`top-up-start.yaml`](../automations/top-up-start.yaml) and [`top-up-near-full.yaml`](../automations/top-up-near-full.yaml) turn it on, or you turn it on by hand. [`top-up-finish.yaml`](../automations/top-up-finish.yaml) and [`top-up-cancel.yaml`](../automations/top-up-cancel.yaml) turn it off. While it is on, the stable output automations, the no output automations and the recovery automation do nothing.
- **`input_boolean.ezhi_hard_top_up`** decides what the PV part of the top-up does. On: mode `No output` and 0 W. Off: mode `Stable output (auto)` and the stable output power. [`top-up-set-mode.yaml`](../automations/top-up-set-mode.yaml) sets the mode, also when you change this toggle during a top-up.
- **`input_boolean.ezhi_top_up_grid_charge`** allows the grid charging. On: from the grid charge start time, if the battery is not full, [`top-up-power.yaml`](../automations/top-up-power.yaml) writes a negative setpoint (also overnight until 09:00). Off: the top-up stays in its PV part until the battery reaches 100 %.
- **`input_datetime.ezhi_last_full_charge`** is set by [`top-up-record-full-charge.yaml`](../automations/top-up-record-full-charge.yaml) whenever the SoC shows 100 %. On the first run, a top-up starts at the next 09:00, because a new date helper starts in 1970. To avoid it, set the helper to the current date and time by hand after creating it.
- **`input_datetime.ezhi_top_up_grid_charge_start`** is the time of day when the grid charging can start (for example 15:00). The season automation sets it. The stable output power or 0 W is used from 09:00 until then.

The mode does not change when the grid charging starts: it stays `No output` (hard) or `Stable output (auto)` (soft), and only the setpoint becomes negative.

## Starting and ending a top-up by hand

- Turn the toggle on to start one. `top-up-set-mode.yaml` sets the mode and `top-up-power.yaml` writes the setpoint. Outside 09:00 to the grid charge start time it goes straight to grid charging, if the grid charge toggle is on.
- A top-up ends by itself, with `Zero export`, when the battery has shown 100 % for a minute. If you start one while the battery is already at 100 %, it ends after the same minute and the notification says that the battery was already full.
- To end it early, select `Zero export`, `Stable output (permanent)` or `No output` yourself, or turn the toggle off. If you turn the toggle off while the mode is still `Stable output (auto)`, `recovery.yaml` returns to `Zero export` after a minute.
- The automatic start and the near full rule only engage from `Zero export` or `Stable output (auto)`. In `Stable output (permanent)` or `No output` they do nothing, but turning the toggle on by hand still starts a top-up and overrides the mode.

## Create them in the UI

Settings > Devices & services > Helpers > Create helper > Toggle (three times), and > Date and/or time (choose "Date and time" for the last full charge and "Time" for the grid charge start). Create each helper with exactly the name from the table.

## Or in `configuration.yaml`

```yaml
input_boolean:
  ezhi_top_up:
    name: EZHI top-up
    icon: mdi:battery-charging-100
  ezhi_hard_top_up:
    name: EZHI hard top-up
    icon: mdi:battery-lock
  ezhi_top_up_grid_charge:
    name: EZHI top-up grid charge
    icon: mdi:transmission-tower-import

input_datetime:
  ezhi_last_full_charge:
    name: EZHI last full charge
    has_date: true
    has_time: true
  ezhi_top_up_grid_charge_start:
    name: EZHI top-up grid charge start
    has_date: false
    has_time: true
```
