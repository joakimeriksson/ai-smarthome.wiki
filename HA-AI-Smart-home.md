Welcome to the ai-smarthome wiki!

This wiki is mainly for notes.

# Home assistant sensor class / device class:
Probably need to change both backend and frontend:
- Backend: (stale) PR for adding sensors: https://github.com/home-assistant/core/pull/45508
- Frontend: Icon-set: https://github.com/home-assistant/frontend/blob/dev/src/common/const.ts
- discussion (voting): https://community.home-assistant.io/t/more-sensor-device-classes-meter-hz-spl/324178

# Icons
- sound pressure: bullhorn-outline
- level: altimeter
- distance: map-marker-distance
- frequency: waveform
- direction/bearing: compass
- speed: speedometer
- mass: scale
- pm2.5: dots-hexagon
- pm10: dots-hexagon


# files

core:
- homeassistant/components/sensor/__init__.py
- homeassistant/components/sensor/device_condition.py
- homeassistant/components/sensor/device_trigger.py
- homeassistant/components/sensor/strings.json 
- homeassistant/const.py
- tests/components/sensor/test_device_trigger.py
- tests/testing_config/custom_components/test/sensor.py

frontend:
- src/common/const.ts