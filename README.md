# Touchscreen operated Smart Sauna Control

_Work in Progress_
<br>

## Key facts
- Hardware: [7-inch IPS touch screen JC1060P470C-I-W-Y](https://de.aliexpress.com/item/1005010023056143.html)
- [ESPHome](https://esphome.io/) as the device builder
   - can be integrated into HomeAssistant
   - can also work fully offline
- Controls: Oven, Steamer, Light, LED-Strip, Fan/Ventilator
- Feature rich capabilities per output:
   - Oven: Two-point or Slow-PWM control
   - Primary Lights: on/off or dimmable (PWM)
   - LED-Strip: Brightness Controll, RGB-Control
   - Fan/Ventilator: Countdown, Speed-Control, Automatic
- Providing messages to HA + display when errors/warnings are detected
- Targeted: Meet the [Made for ESPHome](https://esphome.io/guides/made_for_esphome/) requirements (no official badge targeted)



## Roadmap
```mermaid
---
id: a9baceb0-ef6e-49ae-aabe-d7f27e0a754d
config:
  theme: redux-color
---
timeline
    title Sauna Control – Roadmap

    section Phase 1 – Basics
        POC : Feature configuration (settings checkboxes) : Settings persistence (globals/preferences) : Dynamic display/hiding of UI & entities : Display/touch/Wi-Fi foundation
        MVP : 1x SHT41 (temperature/humidity) : Two-point heater control : Primary light (on/off) : Fan (on/off) : Safety timer (6h)

    section Phase 2 – Core
        Core Functions : PID oven control (slow PWM) : Steamer <br>(humidity regulated): LED Strip brigtness control (PWM) : Fan countdown <br> + Fan speed : Multi-sensor averaging : Calibration (Preferences offsets)

    section Phase 3 – Expansion
        Advanced Features : Captive portal UX refinements :  Door sensor (30s) turn off : LED strip RGB selection : Automatic Fan (temperature/humidity)
        Long-Term Goals : Wired Ethernet support : TimeZone selection : RTC integration (RX8025T) : EN/DE switching in the UI
```

### Status
- POC - done ✔
- MVP - started 🛠️
- Core - open
- Advanced - open
- Long-Term - open

