# Issues to consider

## Integration
* installation of empty SD-Card should be added 
  * (in this flight we didn't format the card prior integration, but storage wasn't run out)
  * (added as a note, final integration manual will be finished after MATeF-3)

## On Board Data Log
* initialization altitude should be changed to 0m __(DONE)__
* on board logging stops at landing mode 
  * should be continued? **(YES)**
  * stop condition? **(NO)**
  * storage space issues **(NO ISSUES WITHOUT ICS)**
  * logging function added to _BEACON_ mode

## UHF Communication
* GND HW configuration should be checked (weak signal processing) 
  * RSSI Threshold should be adjusted __(DONE)__
  * MAX power output should be set and measured __(DONE: +18dBm)__
* consider better antenna for control radio (DVB-T + SDRSharp) __(CONCLUSIONS AFTER MATeF-3)__

## APRS
* altitude data should be added __(DONE)__
* change SSID to 11 ( balloon and aircraft) __(DONE)__

## On Board Temperature Measurement
* re-calibration will be needed in both COM and OBC __(OUT OF SCOPE FOR MATeF-3)__