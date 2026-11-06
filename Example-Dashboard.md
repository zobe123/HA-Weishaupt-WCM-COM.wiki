# Example Dashboard

Entity IDs are assigned by Home Assistant and depend on device names, prior
versions and user renames. Copy the real IDs from **Developer tools → States**
and replace every `sensor.example_...` placeholder below.

## Status and temperatures

Paste this as a card and replace the placeholders:

```yaml
type: entities
title: Weishaupt heating
show_header_toggle: false
entities:
  - entity: sensor.example_status
    name: Controller status
  - entity: sensor.example_operation_phase
    name: Operating phase
  - entity: sensor.example_flame
    name: Flame
  - entity: sensor.example_outside_temperature
    name: Outside temperature
  - entity: sensor.example_flow_temperature
    name: Boiler flow temperature
  - entity: sensor.example_hot_water_temperature
    name: Hot-water temperature
```

Do not copy historic IDs such as `sensor.weishaupt_status` blindly. Select the
entity from the visual card editor whenever possible.

## Temperature history

Use a normal linear axis for heating temperatures:

```yaml
type: history-graph
title: Heating temperatures — 24 hours
hours_to_show: 24
entities:
  - entity: sensor.example_outside_temperature
    name: Outside
  - entity: sensor.example_flow_temperature
    name: Boiler flow
  - entity: sensor.example_hot_water_temperature
    name: Hot water
```

## Burner output gauge

```yaml
type: gauge
entity: sensor.example_burner_output
name: Burner output
min: 0
max: 100
needle: true
severity:
  green: 0
  yellow: 70
  red: 90
```

Only use this card with the actual percentage entity from your installation.

## Time-program card

The integration bundles its own dashboard card:

```yaml
type: custom:weishaupt-time-program-card
title: Weishaupt time programs
```

It opens with the combined active-program overview and keeps the complete
weekly editor under **All programs**. See [Time Programs](./Time-Programs).

## Useful dashboard choices

- Use Tile or Entities cards for current controller states.
- Use History Graph or Statistics Graph for temperatures and percentages.
- Keep diagnostic/expert entities on a separate maintenance view.
- Display the Status enum directly; do not convert its `normal`/`code_*` state
  into a numeric threshold.
- Avoid putting every protocol value on one page. The device pages already
  group entities by boiler and physical heating circuit.
