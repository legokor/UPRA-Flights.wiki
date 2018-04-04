# Issues to consider

## Integration
* installation of empty SD-Card should be added 
  * (in this flight we didn't format the card prior integration, but storage wasn't run out)

## On Board Data Log
* initialization altitude should be changed to 0m
* on board logging stops at landing mode
  * should be continued?
  * stop condition?
  * storage space issues

## UHF Communication
* GND HW configuration should be checked (weak signal processing)
  * RSSI Threshold should be adjusted
  * MAX power output should be set and measured
* consider better antenna for control radio (DVB-T + SDRSharp)

## APRS
* altitude data should be added
* change SSID to 11 ( balloon and aircraft)

## On Board Temperature Measurement
* re-calibration will be needed in both COM and OBC