# Notification toggles

Two toggles switch the notifications of the automations on and off.

| Helper | Type | Name | Entity ID |
|---|---|---|---|
| Phone notifications | Toggle | EZHI phone notifications | `input_boolean.ezhi_phone_notifications` |
| Home Assistant notifications | Toggle | EZHI HA notifications | `input_boolean.ezhi_ha_notifications` |

## What they switch

- **Phone notifications:** the messages sent to your phone (`notify.mobile_app_...`).
- **Home Assistant notifications:** the persistent notifications in Home Assistant, and `notify.notify` in the solar problem notification.

Used by: `connectivity-problem.yaml`, `recovery.yaml`, `top-up-start.yaml`, `top-up-near-full.yaml`, `top-up-power.yaml`, `top-up-finish.yaml` and `solar-problem-notification.yaml`.

The toggles only silence the messages: the actions of the automations (mode changes, setpoints) are not affected. With both toggles off, the two warnings (connectivity problem and solar problem) are silent too.

## Create them in the UI

Settings > Devices & services > Helpers > Create helper > Toggle. Create each helper with exactly the name from the table, and switch both on.

## Or in `configuration.yaml`

```yaml
input_boolean:
  ezhi_phone_notifications:
    name: EZHI phone notifications
    icon: mdi:cellphone-message
  ezhi_ha_notifications:
    name: EZHI HA notifications
    icon: mdi:bell
```
