some devices could be connected to the Race Management system :
* Wireless button,
* automatic glider detection,
* anemometer
* rain sensor

all devices must be connected to F3FCtrl wifi hotspot and send UDP messages in broadcast mode.
The race management system has two detections mode to configure the device connected. One for automatic glider detection for configure the base A or B, and the second for wireless button and configure base A, B, Next button or switch mode with 3 differents events (clicked, short press and long press).
below, you can find messages description :
* automatic glider detection just send "event". it's already implemented in piCAMTracker. You can add this function on other systems
* Wireless button send "wBtn data" (data value : 0 short push, 1 long push, 2 clicked)
* anemometer send "wind windvalue dirvalue" windvalue in meter per seconds, dir value is an angle in degree.
* rain sensor send "rain bool" bool value 1 rain, 0 no rain.