# Alarm Configuration for Error Codes

To create an alarm when a specific error code is detected from the Weishaupt WCM-COM, follow these steps:

# Home Assistant Automation Example

You can create a Home Assistant automation to trigger an alarm when an error code is detected from the heating system.

1. Open Home Assistant and navigate to Settings > Automations & Scenes.
2. Create a new automation with the following details:
```
alias: Alarm bei Fehlercode
description: Löst einen Alarm aus, wenn ein bestimmter Fehlercode erkannt wird
trigger:
  - platform: numeric_state
    entity_id: sensor.weishaupt_error_code
    above: 0  # Alarm bei jedem Fehlercode > 0
condition: []
action:
  - service: notify.notify
    data:
      message: "Alarm: Fehlercode {{ states('sensor.weishaupt_error_code') }} wurde erkannt!"
  - service: persistent_notification.create
    data:
      message: "Die Weishaupt-Heizung hat einen Fehler gemeldet. Fehlercode: {{ states('sensor.weishaupt_error_code') }}."
      title: "Weishaupt Fehleralarm"
mode: single
```

# Explanation

* Trigger: The automation is triggered when the value of sensor.weishaupt_error_code is greater than 0, indicating an error.

* Action: A notification is created to alert you about the error code. This can be a push notification or a persistent notification in Home Assistant.