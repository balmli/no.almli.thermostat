# Virtual thermostat and humidity app

## Device: VThermo

Add a virtual thermostat to a zone with a temperature sensor and it will turn on / off heaters in the same zone. The virtual thermostat will start operating when the target temperature has been set.

Use a door/window sensor in the same zone to automatically turn off the heater on a contact alarm. This can be enabled with the 'Turn off if contact alarm' - checkbox in 'Advanced settings'.

#### Master thermostat

The virtual thermostat can be used as a 'master thermostat'. As a master thermostat it will update the target temperature of other thermostats. Not only other VThermo - termostats, but standard phyical thermostats as well.

In Advanced settings, you can choose zones to control:

- same zone
- sub zones, just one level down
- all sub zones, all levels down

Select 'Update other thermostats' to update other thermostats and 'Update other VThermos' to update other virtual thermostats.

#### Temperature sensors

You can select the temperature sensors the virtual thermostat will take into consideration when calculation its temperature.

In Advanced settings, you can choose the types of temperature sensors: standard, other thermostats, other VThermo - thermostats and other devices with a temperature capability.

You can use temperature sensors from the same zone, from the parent zone, and from the sub zones.

VThermo supports sensor and physical thermostat capabilities declared in Celsius or Fahrenheit. Calculations use Celsius internally and convert at the Homey API boundary according to each capability's unit metadata, allowing Celsius and Fahrenheit devices to be used together.

#### Triggers

- Turned on
- Turned off
- The target temperature changed
- The temperature became greater than X °C
- The temperature became less than X °C
- The temperature changed
- Heating turned off
- Heating turned on

#### Conditions

- Is switched on / off
- Thermostat is active / idle

#### Actions

- Turn on
- Turn off
- Toggle on / off
- Set the target temperature
- Enable / disable 'Invert switch'
- Update temperature to X °C
- Update target temperature min, max and step
- Update target temperature offset
- Enable / disable target temperature update

## Device: VHumidity

Add a virtual humidity controller to a zone with a humidity sensor and it will turn on / off fans in the same zone.

Fans will turn on if the humidity is larger than the target humidity, and off if less than the target humidity. For humidifiers the logic can be inverted, by selecting the 'Invert for humidifier' - checkbox in 'Advanced settings'.

#### Triggers

- Turn on
- Turn off
- Toggle on / off
- The humidity became greater than X
- The humidity became less than X
- The humidity changed
- Humidity device turned off
- Humidity device turned on
- Target humidity changed

#### Conditions

- Is switched on / off
- Humidity has decreased more than X % points last Y minutes
- Humidity has increased more than X % points last Y minutes
- Humidity device is active/idle

#### Actions

- Turn on
- Turn off
- Toggle on / off
- Set the target humidity

## Details about Advanced settings

#### Temperature

- Temperature calculation method: select between 'Average', 'Minimum', 'Maximum', 'Newest' or 'Manual'. Manual is used when updating the temperature with a flow, e.g. from a temperature sensor in another zone.
- Validate temperatures: to only accept temperatures in the validate min / max range. This can be used if the temperature sensor reports invalid temperatures, eg. 0 or 100 °C.
- Minimum validate temperature (°C): temperatures below this value will not be used when calculating the temperature.
- Maximum validate temperature (°C): temperatures above this value will not be used when calculating the temperature.
- Ignore old measurements: to ignore old measurements, set a value larger than 0. A value of eg. 7200 will ignore meaurements older than 2 hours (7200 seconds). Only used for Average, Minimum and Maximum, and when there are two or more sensors.

#### Temperature sensors in the same zone

Select which temperature sensors to be used from the same zone as the virtual thermostat.

- standard temperature sensors
- other thermostats
- other devices with a temperature capability

#### Temperature sensors from the parent zone

Select temperature sensors from the parent zone of the virtual thermostat:

- standard temperature sensors
- other thermostats
- other VThermo - thermostats
- other devices with a temperature capability

#### Temperature sensors from sub zones (one level)

Select temperature sensors from the sub zones of the virtual thermostat, just one level down.

- standard temperature sensors
- other thermostats
- other VThermo - thermostats
- other devices with a temperature capability

#### Control devices in the same zone

- Heaters: uncheck this if controlling heaters in the same zone is not desired.
- Thermostats: check this to control thermostats in the same zone. This is achieved by setting the target temperature above / below the measured temperature.

#### Control devices in sub zones (one level)

- Heaters: check this to control heaters in sub zones (one level down)
- Thermostats: check this to control thermostats in sub zones (one level down). This is achieved by setting the target temperature above / below the measured temperature.

#### Target temperature

- Target temperature offset (°C): offset when the target temperature is updated from a master VThermo - thermostat.
- Target temperature update enabled: uncheck to disable being updated from a master VThermo - thermostat.
- Minimum target temperature (°C): minimum value for the target temperature between -10 °C and 150 °C.
- Maximum target temperature (°C): maximum value for the target temperature between -10 °C and 150 °C.
- Target temperature step (°C): select between step of 0.25 °C and 0.50 °C for the target temperature.

#### Target temperature in the same zone

- From other thermostat: check this to update target temperature on this VThermo from another thermostat in the same zone.
- Update other thermostats: check this to update the target temperature of other thermostats in the same zone.

#### Target temperature to sub zones (one level)

- Update other VThermos: check this to update the target temperature of other VThermo - thermostats in sub zones (one level down).
- Update other thermostats: check this to update the target temperature of other thermostats in sub zones (one level down).

#### Target temperature to sub zones (all levels)

- Update other VThermos: check this to update the target temperature of other VThermo - thermostats in all sub zones (all levels down).
- Update other thermostats: check this to update the target temperature of other thermostats in all sub zones (all levels down).

#### Contact and motion alarms

- Turn off if contact alarm: check this to turn off heaters if there is a contact alarm in the same zone as the virtual thermostat.
- Turn on if motion alarm: check this to turn on heaters if there is a motion alarm in the same zone as the virtual thermostat.

#### General settings

- Hysteresis: use a positive value to avoid switching the thermostat on and off too often. Example: with a value of 0.5 and a target temperature of 20.0 °C, the thermostat switches on below 19.5 °C and off above 20.5 °C. A value of 0 is supported and switches whenever the temperature crosses the target, but it can cause rapid switching and may reduce relay or heater lifetime. At exactly the target, the current state is retained.
- Invert switch: check this and the thermostat will switch on if above the target, and switch off if below the target.
- On / off enabled: uncheck this to disable the thermostat On / Off - switch.
- Turn heaters off when switched off: when checked (default), switching the thermostat off turns the controlled heaters off and keeps them off. When unchecked, switching the thermostat off only stops it from controlling the heaters. A heater that is on then stays on until you, a Flow or the heater itself turns it off, or the thermostat is switched on again and takes over, so make sure the heater has its own temperature limit. Controlled physical thermostats follow the same rule.

#### Timing

- Delay in milliseconds between switching devices: if this value is set to a number larger than zero, it will add a delay between switching each devices on / off. This might help

#### Safety and recovery behavior

VThermo does not automatically turn heaters off when a temperature input is missing, a calculation fails, or the app stops. Retaining the existing output avoids an unexpected loss of heating during a sensor or software outage. Transient calculation failures are retried after 5 seconds, 30 seconds, and 2 minutes; a later device event can start a fresh calculation sequence.

No software default is safe for every home: retaining heat can risk overheating, while forcing heat off can risk a cold house or frozen pipes. VThermo is automation software, not a certified safety controller. Use independent hardware minimum/maximum temperature protection appropriate for the installation.

## Feedback:

Please report issues at the [issues section on Github](https://github.com/balmli/no.almli.thermostat/issues).

## Release Notes:

See [CHANGELOG.md](CHANGELOG.md).
