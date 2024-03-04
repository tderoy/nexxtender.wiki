# Here you will find some lovelace examples

## Dynamic Button Picture Elements for Nexxtender Charging

![eco-private.png](materials/documentation/images/eco-private.png)
![max-private.png](materials/documentation/images/max-private.png)
![plug-cable.png](materials/documentation/images/plug-cable.png)
![start-charging.png](materials/documentation/images/start-charging.png)

### Materials

This Lovelace configuration utilizes the following types:

* [conditional](https://www.home-assistant.io/dashboards/conditional/)
* [picture-elements](https://www.home-assistant.io/dashboards/picture-elements)
* [image](https://www.home-assistant.io/dashboards/picture-elements/#image-element)
* [state-label](https://www.home-assistant.io/dashboards/picture-elements/#state-label)

The images used are available in the images folder of this wiki, make sure to put them at the correct place:

* [nexxtender-background.png](materials/lovelace/images/nexxtender-background.png)
* [nexxtender-blue.png](materials/lovelace/images/nexxtender-blue.png)
* [nexxtender-green.png](materials/lovelace/images/nexxtender-green.png)
* [nexxtender-grey.png](materials/lovelace/images/nexxtender-grey.png)

### About the Lovelace Interface

The Lovelace interface has been designed around the state of `sensor.nexxtender_charging_phase_count`.
A value of `0` indicates that no charging is in progress, while any other value indicates an ongoing charge.

Based on this logic, buttons have been implemented to perform the following actions:

* When `sensor.nexxtender_status` is set to `Plugged`, charging can be initiated using `button.nexxtender_start_charge_max`.
* During a charging session:
  * A button allows switching to `Max` mode when `sensor.nexxtender_car_power_mode` is set to `Eco`.
  * Another button enables switching to `Eco` mode when `sensor.nexxtender_charging_mode` is set to `Max`.
  * A separate button is provided to stop the charging process, accessible via `button.nexxtender_stop_charging`.
* When `sensor.nexxtender_status` indicates an `Unplugged` state, a markdown card displays the message: `Plug in the cable to start charging`.

Additionally, various other pieces of information are shown during the charging process:

* `sensor.nexxtender_car_power`
* `sensor.nexxtender_car_current`
* `sensor.nexxtender_energy`

The Lovelace interface also retrieves status information from the car sensor to provide extra details. 
If these sensors are available in your integration, feel free to adapt the Lovelace interface to replace with the correct sensor:

* `{{ SENSOR_ESTIMATED_CHARGING_FINISH_TIME }}`: represents the estimated charging finish time
* `{{ SENSOR_BATTERY_CHARGE_LEVEL }}`: represents the battery charge level
* `{{ SENSOR_ELECTRIC_RANGE }}`: represents the current electric range

<details><summary>Show markdown code</summary>

```yaml
type: vertical-stack
cards:
  - type: picture-elements
    image: /local/images/nexxtender-background.png
    elements:
      - type: image
        entity: sensor.nexxtender_status
        state_image:
          Unknown: /local/images/nexxtender-grey.png
          Unplugged: /local/images/nexxtender-grey.png
          Plugged: /local/images/nexxtender-green.png
          Charging: /local/images/nexxtender-blue.png
        style:
          top: 50%
          left: 50%
          width: 100%
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_phase_count
            state_not: '0'
          - entity: sensor.nexxtender_car_power_mode
            state_not: Not charging
        elements:
          - type: state-label
            style:
              top: 17%
              left: 75%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_car_power_mode
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 34%
              left: 78%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_car_power
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 42%
              left: 79%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_car_current
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 50%
              left: 76%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_energy
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 94%
              left: 25%
              font-weight: bold
            entity: {{ SENSOR_ESTIMATED_CHARGING_FINISH_TIME }}
      - type: state-label
        state_color: true
        entity: {{ SENSOR_BATTERY_CHARGE_LEVEL }}
        style:
          top: 94%
          left: 81%
          font-weight: bold
      - type: state-label
        state_color: true
        entity: {{ SENSOR_ELECTRIC_RANGE }}
        style:
          top: 94%
          left: 93%
          font-weight: bold
  - type: conditional
    conditions:
      - condition: state
        entity: sensor.nexxtender_status
        state: Plugged
    card:
      type: button
      show_name: true
      show_icon: false
      tap_action:
        action: toggle
      entity: button.nexxtender_start_charge_max
      name: Start Charging
  - type: conditional
    conditions:
      - condition: state
        entity: sensor.nexxtender_status
        state: Charging
    card:
      type: horizontal-stack
      cards:
        - type: conditional
          conditions:
            - condition: state
              entity: sensor.nexxtender_car_power_mode
              state: Eco
          card:
            type: button
            show_name: true
            show_icon: false
            tap_action:
              action: toggle
            entity: button.nexxtender_start_charge_max
            name: Switch to MAX mode
        - type: conditional
          conditions:
            - condition: state
              entity: sensor.nexxtender_car_power_mode
              state: Max
          card:
            type: button
            show_name: true
            show_icon: false
            tap_action:
              action: toggle
            entity: button.nexxtender_start_charge_eco
            name: Switch to ECO mode
        - type: button
          show_name: true
          show_icon: false
          tap_action:
            action: toggle
          entity: button.nexxtender_stop_charging
          name: Stop Charging
  - type: conditional
    conditions:
      - condition: state
        entity: sensor.nexxtender_status
        state: Unplugged
    card:
      type: markdown
      content: <center>Plug in the cable to start charging.</center>
```

</details>