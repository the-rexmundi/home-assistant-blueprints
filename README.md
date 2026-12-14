# Home Assistant Blueprints

A collection of simple, practical automation blueprints for Home Assistant.

---

## 1. Simple Trigger with State Control

Turns a light, switch, fan, climate entity, or other target on/off based on a single boolean trigger (motion sensor, presence sensor, boolean helper, or group), with an optional **condition-only** State Control check.

- **Single Trigger:** Turns the target ON when the trigger goes `on`, and turns it OFF after remaining `off` for the configured delay (default: 10 minutes).
- **Condition-Only State Control:** The State Control entity is never a trigger—changing it to the required state while the trigger is already `on` will not fire the automation.
- **Generic Target + Optional Light Control:** Works with any turn-on/turn-off entity (`light`, `switch`, `fan`, `climate`, etc.), with optional brightness, colour temperature, RGB colour, and transition settings for lights.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fthe-rexmundi%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fsimple-trigger-with-state-control)

[View YAML](https://github.com/the-rexmundi/home-assistant-blueprints/blob/main/simple-trigger-with-state-control)

---

## 2. Auto Off After X Minutes

Automatically turns off specified lights or switches after they have been `on` for a configured number of minutes (default: 30 minutes) and logs the action to the Home Assistant Logbook.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fthe-rexmundi%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fauto-off-after-x-minutes.yaml)

[View YAML](https://github.com/the-rexmundi/home-assistant-blueprints/blob/main/auto-off-after-x-minutes.yaml)

---

## 3. ZHA - Smart Knob for Lights with XY Colour Mode

Control ZHA lights (supporting `xy` / `rgb` and `color_temp` modes) using a Moes Smart Knob (`TS004F`):

- **Rotate left/right:** Smoothly adjust brightness.
- **Press + rotate left/right:** Adjust colour temperature or hue.
- **Single press:** Toggle light(s).
- **Long press:** Switch between colour temperature and RGB modes.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fthe-rexmundi%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fzha_moes_lights_xy.yaml)

[View YAML](https://github.com/the-rexmundi/home-assistant-blueprints/blob/main/zha_moes_lights_xy.yaml)
