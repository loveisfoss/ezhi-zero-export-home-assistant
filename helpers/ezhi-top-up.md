# Helpers for top-up

The [weekly top-up charge](../README.md#weekly-top-up-charge) uses three helpers of its own, plus number helpers for the interval and the grid charge powers.

| Helper | Type | Name | Entity ID |
|---|---|---|---|
| Top-up | Toggle | EZHI top-up | `input_boolean.ezhi_top_up` |
| Last full charge | Date and time | EZHI last full charge | `input_datetime.ezhi_last_full_charge` |
| Grid charge start | Time only | EZHI top-up grid charge start | `input_datetime.ezhi_top_up_grid_charge_start` |

The interval and the grid charge powers are number helpers in [`ezhi-adjustable-values.md`](ezhi-adjustable-values.md): `input_number.ezhi_top_up_interval` and `input_number.ezhi_grid_charge_power_to_89`, `..._90_94` and `..._95_100`.

## What they do

- **`input_boolean.ezhi_top_up`** is on while a top-up is in progress. [`top-up-start.yaml`](../automations/top-up-start.yaml) turns it on, or you turn it on by hand. [`top-up-finish.yaml`](../automations/top-up-finish.yaml) and [`top-up-cancel.yaml`](../automations/top-up-cancel.yaml) turn it off. While it is on, the stable output automations and the recovery automation do nothing.
- **`input_datetime.ezhi_last_full_charge`** is set by [`top-up-record-full-charge.yaml`](../automations/top-up-record-full-charge.yaml) whenever the SoC shows 100 %. On the first run, a top-up starts at the next 09:00, because a new date helper starts in 1970. To avoid it, set the helper to the current date and time by hand after creating it.
- **`input_datetime.ezhi_top_up_grid_charge_start`** is the time of day when the top-up switches from the stable output power to grid charging (for example 15:00). The stable output power is used from 09:00 until then. At any other time the top-up grid charges, also overnight.

## Starting and ending a top-up by hand

- Turn the toggle on to start one. [`top-up-toggled-on-set-stable-output-auto.yaml`](../automations/top-up-toggled-on-set-stable-output-auto.yaml) sets the mode to `Stable output (auto)`, and [`top-up-power.yaml`](../automations/top-up-power.yaml) writes the setpoint. Outside 09:00 to the grid charge start time it goes straight to grid charging.
- A top-up ends by itself, with `Zero export`, when the battery has shown 100 % for a minute. If you start one while the battery is already at 100 %, it ends after the same minute and the notification says that the battery was already full.
- To end it early, select `Zero export`, `Stable output (permanent)` or `No output`, or turn the toggle off. If you turn the toggle off while the mode is still `Stable output (auto)`, `recovery.yaml` returns to `Zero export` after a minute.

## Create them in the UI

Settings > Devices & services > Helpers > Create helper > Toggle, and > Date and/or time (choose "Date and time" for the last full charge and "Time" for the grid charge start). Set the grid charge start to the time you want.

## Or in `configuration.yaml`

```yaml
input_boolean:
  ezhi_top_up:
    name: EZHI top-up
    icon: mdi:battery-charging-100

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
