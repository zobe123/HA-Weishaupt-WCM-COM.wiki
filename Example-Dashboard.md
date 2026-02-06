## Screenshot:
![image](https://github.com/user-attachments/assets/4667990f-46ad-4818-bf62-e7a707136920)

## Code: 

Below is a simple example of a Lovelace view that shows the most important sensors from the Weishaupt WCM-COM integration. You can add this to your dashboard in YAML mode (or replicate it in the UI editor).                                                                              
```
views:
  - title: Weishaupt Heating Dashboard
    path: weishaupt_dashboard
    badges: []
    cards:
      - type: gauge
        entity: sensor.weishaupt_laststellung
        name: Laststellung
        min: 0
        max: 100
        unit: '%'
        needle: true
        severity:
          green: 0
          yellow: 30
          red: 70
      - type: entities
        title: Betriebszustände
        entities:
          - entity: sensor.weishaupt_flamme
            name: Flamme
            icon: mdi:fire
            state_color: true
          - entity: sensor.weishaupt_heizung
            name: Heizung
          - entity: sensor.weishaupt_warmwasser
            name: Warmwasser
          - entity: sensor.weishaupt_betriebsphase
            name: Betriebsphase
          - entity: sensor.weishaupt_pumpe
            name: Pumpe
      - type: entities
        title: Temperaturwerte
        entities:
          - entity: sensor.weishaupt_aussentemperatur
            name: Außentemperatur
          - entity: sensor.weishaupt_gedampfte_aussentemperatur
            name: Gedämpfte Außentemperatur
          - entity: sensor.weishaupt_vorlauftemperatur
            name: Vorlauftemperatur
          - entity: sensor.weishaupt_warmwassertemperatur
            name: Warmwassertemperatur
          - entity: sensor.weishaupt_abgastemperatur
            name: Abgastemperatur
      - type: entities
        title: Weitere Werte
        entities:
          - entity: sensor.weishaupt_warmeanforderung
            name: Wärmeanforderung
          - entity: sensor.weishaupt_puffer_oben
            name: Puffer Oben
          - entity: sensor.weishaupt_gasventil_1
            name: Gasventil 1
          - entity: sensor.weishaupt_gasventil_2
            name: Gasventil 2
      - type: history-graph
        entities:
          - entity: sensor.weishaupt_aussentemperatur
          - entity: sensor.weishaupt_gedampfte_aussentemperatur
          - entity: sensor.weishaupt_vorlauftemperatur
          - entity: sensor.weishaupt_warmwassertemperatur
          - entity: sensor.weishaupt_abgastemperatur
        hours_to_show: 24
        refresh_interval: 300
        title: Temperaturverlauf
        logarithmic_scale: true
        max_y_axis: 75

```