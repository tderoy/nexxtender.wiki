# Here you will find some lovelace examples

## Dynamic Button Picture Elements for Nexxtender Charging

![nexxtender-lovelace.gif](./images/nexxtender-lovelace.gif)

### Materials

This Lovelace configuration utilizes the following types:

* [conditional](https://www.home-assistant.io/dashboards/conditional/)
* [picture-elements](https://www.home-assistant.io/dashboards/picture-elements)
* [image](https://www.home-assistant.io/dashboards/picture-elements/#image-element)
* [state-label](https://www.home-assistant.io/dashboards/picture-elements/#state-label)

The images used are available in the images folder of this wiki:

* [nexxtender-background.png](./images/nexxtender-background.png)
* [nexxtender-blue.png](./images/nexxtender-blue.png)
* [nexxtender-green.png](./images/nexxtender-green.png)
* [nexxtender-grey.png](./images/nexxtender-grey.png)

### About the Lovelace Interface

The Lovelace interface has been constructed around the state of `sensor.nexxtender_charging_basic_phase_count`. When set to 0, it indicates that no charging is in progress. Conversely, any other value indicates an ongoing charge. Based on this logic, buttons have been implemented to enable the following actions:

* When `sensor.nexxtender_charging_basic_status` is set to "plugged," a charge can be initiated using `button.nexxtender_start_charge_max`.
* When `sensor.nexxtender_charging_basic_status` indicates a charging state:
    * A button is created to switch to "Max Private" when `sensor.nexxtender_charging_mode` is set to "Eco Private."
    * A button is created to switch to "Eco Private" when `sensor.nexxtender_charging_mode` is set to "Max Private."
    * A button is provided to stop the charging process using `button.nexxtender_stop_charging`.
* When `sensor.nexxtender_charging_basic_status` indicates an unplugged state, a markdown card is displayed with the following text: "Plug in the cable to start charging."

Additionally, other information is displayed during charging:

* `sensor.nexxtender_charging_car_p1`
* `sensor.nexxtender_charging_car_l1`
* `sensor.nexxtender_charging_basic_energy`

<details><summary>Show markdown code</summary>

```yaml
type: vertical-stack
cards:
  - type: picture-elements
    image: /local/images/nexxtender-background.png
    elements:
      - type: image
        entity: sensor.nexxtender_charging_basic_status
        state_image:
          offline: /local/images/nexxtender-grey.png
          unplugged: /local/images/nexxtender-grey.png
          plugged: /local/images/nexxtender-green.png
          charging: /local/images/nexxtender-blue.png
        style:
          top: 50%
          left: 50%
          width: 100%
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_basic_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 17%
              left: 75%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_charging_mode
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_basic_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 34%
              left: 78%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_charging_car_p1
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_basic_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 42%
              left: 79%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_charging_car_l1
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_basic_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 50%
              left: 76%
              font-weight: bold
              color: '#000000'
            entity: sensor.nexxtender_charging_basic_energy
      - type: conditional
        conditions:
          - entity: sensor.nexxtender_charging_basic_phase_count
            state_not: '0'
        elements:
          - type: state-label
            style:
              top: 94%
              left: 25%
              font-weight: bold
            entity: sensor.volvo_vin_estimated_charging_finish_time
      - type: state-label
        state_color: true
        entity: sensor.volvo_vin_battery_charge_level
        style:
          top: 94%
          left: 81%
          font-weight: bold
      - type: state-label
        state_color: true
        entity: sensor.volvo_vin_electric_range
        style:
          top: 94%
          left: 93%
          font-weight: bold
  - type: conditional
    conditions:
      - condition: state
        entity: sensor.nexxtender_charging_basic_status
        state: plugged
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
        entity: sensor.nexxtender_charging_basic_status
        state: charging
    card:
      type: horizontal-stack
      cards:
        - type: conditional
          conditions:
            - condition: state
              entity: sensor.nexxtender_charging_mode
              state: Eco Private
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
              entity: sensor.nexxtender_charging_mode
              state: Max Private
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
        entity: sensor.nexxtender_charging_basic_status
        state: unplugged
    card:
      type: markdown
      content: <center>Plug in the cable to start charging.</center>
```