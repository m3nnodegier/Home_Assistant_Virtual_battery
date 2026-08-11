# Home_Assistant_Virtual_battery
Virtual Battery in Home Assistant to simulate home-battery to validate the usefulness before buying one

## Installation

- Update config.yaml to include package folder

add this line:
```
homeassistant:
  packages: !include_dir_named packages
```

- Place file in battery_simulation.yaml in folder /homeassistant/packages/battery_simulation.yaml

- Create new Dashboard
paste content of file dashboard_virtual_battery.yaml in yaml editor.

# Result


![Project Logo](images/groene_battery_v1.png "Groen batterij version 1")
