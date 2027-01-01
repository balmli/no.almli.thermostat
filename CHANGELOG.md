# Release notes

#### 1.12.0

- New VThermo setting "Turn heaters off when switched off" (on by default). Uncheck it if you want VThermo to leave your heaters alone when it is switched off.
- Maintenance update with improved stability.

#### 1.11.1

- Improved Homey device subscription refresh and API lifecycle cleanup
- Added bounded recovery for transient calculation failures
- Await physical device updates and preserve the latest command while confirmation is pending
- Preserve heater outputs when temperature input is temporarily unavailable
- Added correct Celsius/Fahrenheit conversion at the Homey API boundary
- Fixed duplicate temperature and humidity readings when using multiple zones
- Added support for zero hysteresis and zero target-temperature limits
- Fixed stale-measurement fallback and maximum-age handling
- Fixed VThermo reactivation after enabling on/off control
- Fixed zero-valued humidity history and invalid logger-level errors

#### 1.10.4

- Fixes for Homey Pro 2023

#### 1.10.3

- Fixes for Homey Pro 2023

#### 1.10.2

- Fixes for Homey Pro 2023

#### 1.10.1

- Fixes for homey-api and Homey Pro 2023

#### 1.10.0

- Updated to homey-api

#### 1.9.2

- Avoid black screen in mobile app for 'Heating turned off' trigger

#### 1.9.1

- Added option to ignore measurements older than X seconds

#### 1.9.0

- Added option to ignore temperature measurements older than X seconds

#### 1.8.5

- Fixed switching for fans in VHumidity

#### 1.8.4

- Changes to "virtual class" must be taken into account

#### 1.8.3

- Fixed manual setting of temperature
- Fixed brand color

#### 1.8.2

- Added option to control physical thermostats

#### 1.8.1

- Fixed VHumidity Humidity has increased/decreased conditions

#### 1.8.0

- Added option to validate temperatures
- Stability improvements
- Migrated to SDK3

#### 1.7.0

- Added flow to manually update the temperature, e.g. from a temperature sensor in another zone

#### 1.6.0

- Added setting and action to update 'Target temperature update enabled'
- Added setting to turn on if motion alarm in the same zone

#### 1.5.1

- Min. and max. target temperatures can be updated between -10 °C and +150 °C

#### 1.5.0

- Min. and max. target temperatures can be updated between -10 °C and +60 °C
- Added flow to update 'Target temperature min, max and step'
- Added flow to update 'Target temperature offset'

#### 1.4.0

- Added setting to change step for target temperature
- Added flow to update 'Invert switch'

#### 1.3.8

- Skip values from unavailable devices

#### 1.3.7

- Updated community id

#### 1.3.6

- Fix to refresh devices on app updates

#### 1.3.5

- Fix to refresh devices on a fixed interval

#### 1.3.4

- Fixed bug in 'On / off enabled'

#### 1.3.3

- Fixed change log.

#### 1.3.2

- Fixed initialization bug.

#### 1.3.1

- Added support to control heaters in sub zones (one level down).

#### 1.2.3

- Added 'Newest' as calculation method for temperature and humidity.
- Handle adding several devices at the same time.
- Updated Athom api.

#### 1.2.2

- Fixed refresh bug in VHumidity.

#### 1.2.1

- Allow update both from and to another thermostat.

#### 1.2.0

- Added support for master thermostats, e.g. update target temperatures on other thermostats.
- Added support for temperatures from other zones.
- Added calculation methods for temperature and humidity (average, minimum, maximum).
- Reduced memory consumption.

#### 1.1.21

- Added setting to disable switching devices off.
- Added on / off capability for VHumidity.
- Added view for the target humidity for VHumidity.

#### 1.1.20

- Updated Athom api.

#### 1.1.19

- Avoid triggers firing two times.

#### 1.1.18

- Update temperature and humidity even if the target has not been set.

#### 1.1.17

- You can set a delay after each device has been switched on / off.
- Thermostats can be used as temperature sensors.

#### 1.1.16

- Fixes to avoid timeouts.

#### 1.1.15

- Timeout fixes.

#### 1.1.14

- VThermo: Added an option to invert switching.

#### 1.1.13

- Updated Athom api.
- Fix timeouts, issue #23.

#### 1.1.11

- Updated Athom api.
- VThermo: added option to turn off if contact alarm.

#### 1.1.10

- VHumidity: Added condition 'Humidity has increased more than [x] % points last [y] minutes'
- VHumidity: Added condition 'Humidity has decreased more than [x] % points last [y] minutes'
- Updated athom-api
- VThermo: only trigger on/off if on/off has changed.
- VHumidity: only trigger on/off if on/off has changed.

#### 1.1.7

- Bugfix, ref. issue #18

#### 1.1.5

- Updated athom-api
- Possible to turn on / off directly from the app (quick-toggle, device must be reinstalled)

#### 1.1.4

- VHumidity: Added an option to support humidifiers.

#### 1.1.3

- Added tests
- Minor bug fixes

#### 1.1.2

- Support switching virtual devices (heaters and fans).
- Catch errors when switching heaters and fans on or off.

#### 1.1.1

- Fix if zero (0) degrees.

#### 1.1.0

- Added VHumidity device

#### 1.0.1

- Changed min. temperature from 5 to 1 deg.

#### 1.0.0

- Stable for app store
