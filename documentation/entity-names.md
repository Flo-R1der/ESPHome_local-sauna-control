

|  | Oven | Temperature / Humidity | Door Sensor | Steamer | Lights (Primary) | LED Strip | Fan |
|---|---|---|---|---|---|---|---|
| Feature enabled (Entity) | – *(always active)* | – *(always active)* | `door_sensor_enabled` | `steamer_enabled` | `lights_enabled` | `led_enabled` | `fan_enabled` |
| Feature enabled (UI) | – *(always active)* | – *(always active)* | `door_sensor_enabled_ui` | `steamer_enabled_ui` | `lights_enabled_ui` | `led_enabled_ui` | `fan_enabled_ui` |
| Feature behavior (Entity) | `oven_behavior` | `sensor_quantity` | `door_behavior` | – *(only %)* | `lights_behavior` | – *(later)* | `fan_behavior` |
| Feature behavior (UI) | `oven_behavior_ui` | `sensor_quantity_ui` | `door_behavior_ui` | – *(only %)* | `lights_behavior_ui` | – *(later)* | `fan_behavior_ui` |
| Control Entity | `oven_control` ¹ | – *(only sensor)* | – *(only sensor)* | `steamer_control` | `lights_control` | `led_percentage` ³ | `fan_speed`, <br>`fan_countdown`, <br>`fan_switch` |
| Control UI | `oven_control_ui` ¹,<br>`start_stop_button_ui` | – *(only sensor)* | – *(only sensor)* | `steamer_percentage_ui` | `lights_switch_ui`,<br>`lights_percentage_ui` | `led_percentage_ui` ³ | `fan_speed_ui`,<br>`fan_countdown_ui`,<br>`fan_switch_ui` |
| Status Bar UI (top) | `oven_status_bar_ui` | – *(only dashboard)* ² | `door_status_bar_ui` | `steamer_status_bar_ui` | `lights_status_bar_ui` | `led_status_bar_ui` | `fan_status_bar_ui` |
| State Text UI (dashboard) | `oven_state_led_ui`,<br>`target_temp_text_ui`,<br>`oven_countdown_ui` | `sauna_temperature_ui` ²,<br>`sauna_humidity_ui` ² | – *(only status bar)* | `steamer_state_text_ui` | `lights_state_text1_ui`, <br>`lights_state_text2_ui` | `led_state_text_ui` | `fan_state_text1_ui`, <br>`fan_state_text2_ui`, <br>`fan_state_text3_ui` |
| Input / Output | `oven_output` | `sauna_temperature`,<br>`sauna_humidity` | `door_sensor` | `steamer_output` | `lights_output` | `led_output` | `fan_output` |

¹ this is the exposed control (Display + HA), internally there will be more entities to cover the `climate.bang_bang` and `climate.pid`   
² always visible on the left half of the dashboard  
³ more will be added later  

