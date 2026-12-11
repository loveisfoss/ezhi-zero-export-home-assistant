# Seasons

Two helpers let the battery limits and a few other values change with the season, automatically.

| Helper | Type | Name | Entity ID |
|---|---|---|---|
| Season | Dropdown (`Summer`, `Mid-season`, `Winter`) | EZHI season | `input_select.ezhi_season` |
| Season auto | Toggle | EZHI season auto | `input_boolean.ezhi_season_auto` |

## Values per season

| Season | Months | Inverter min SOC | Discharge protection | Low battery level | Recovery level | Grid charge start | Max power limit |
|---|---|---|---|---|---|---|---|
| Summer | April to September | 20 % | 27 % | 32 % | 37 % | 19:00 | 800 W |
| Mid-season | March and October | 25 % | 32 % | 37 % | 42 % | 15:00 | 600 W |
| Winter | November to February | 30 % | 37 % | 42 % | 47 % | 14:00 | 400 W |

These are my values. Change them in the `table` variable of [`season-apply.yaml`](../automations/season-apply.yaml).

## How it works

- [`season-select.yaml`](../automations/season-select.yaml) sets the season from the month. It runs every day at 00:05, when Home Assistant starts and when "season auto" is switched on, and only while "season auto" is on.
- [`season-apply.yaml`](../automations/season-apply.yaml) writes the values of the new season when the season changes. It does not run at a restart, so a value you changed by hand stays until the next season change.
- It writes the inverter's minimum SOC and discharge protection (number entities of the integration), the low battery level, the recovery level, the maximum power limit and the grid charge start time. The two inverter numbers are written in an order that keeps the discharge protection above the minimum SOC: protection first when the values go up, minimum SOC first when they go down.
- To pick a season by hand, switch "season auto" off and select the season.
- In cloud mode (local mode off), writes to the inverter numbers have no effect. If a season changed while local mode was off, select the season again after switching local mode on.
- Check the `min`, `max` and `step` attributes of the two inverter number entities in Developer Tools > States: they must accept the values in the table.

## Create them in the UI

Settings > Devices & services > Helpers > Create helper > Dropdown (options `Summer`, `Mid-season`, `Winter`) and > Toggle. Create each helper with exactly the name from the table: Home Assistant builds the entity ID from the name.

## Or in `configuration.yaml`

```yaml
input_select:
  ezhi_season:
    name: EZHI season
    options:
      - Summer
      - Mid-season
      - Winter
    icon: mdi:weather-sunny

input_boolean:
  ezhi_season_auto:
    name: EZHI season auto
    icon: mdi:calendar-sync
```
