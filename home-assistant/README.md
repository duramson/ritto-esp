# Home Assistant automations

Example automations that build on the entities exposed by the ESPHome node.
They are translated to English and have all secrets replaced by placeholders
(`<...>`). Import them through the GUI (three-dot menu > Edit in YAML) or paste
them into `automations.yaml`, then fill in your own values. In `automations.yaml`
every automation is one list entry, so put `- ` in front of its first line and
indent the rest by two spaces.

All four expect the Telegram bot integration to be set up, with your chat id among
the allowed ones.

## Entities provided by the ESPHome node

| Entity | Purpose |
| --- | --- |
| `binary_sensor.ritto_intercom_doorbell_apartment` | Apartment bell rang |
| `binary_sensor.ritto_intercom_doorbell_main` | Main door bell rang |
| `button.ritto_intercom_open_door` | Pulses the door opener |

Exact entity ids depend on the `name:` in the ESPHome config.

## Extra helper

- `input_boolean.postmodus` - enables "post mode" (auto-open the main door a
  few seconds after ringing). Create it under Settings > Devices & Services >
  Helpers.

## Files

| File | What it does |
| --- | --- |
| `doorbell-notification.yaml` | Telegram message on ring, inline open-door button, post-mode auto-open, retry loop |
| `open-door-callback.yaml` | Handles the inline "open door" button press |
| `postmode-toggle.yaml` | `/postmode_on`, `/postmode_off`, `/postmode` commands |
| `webhook-access.yaml` | Per-person webhooks to open the door (iOS Shortcut / Android) |
