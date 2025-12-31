# esphome-switch-with-manual-override

This device uses momentary switch to control LED strip. Short press to turn the strip on and off, long press to set the brightness. It utilitizes ESPHome project to allow controll of the LED strips over Homeassistant. It also contains 3 way switch, that has always priority over ESPHome commands. In first position, the LED strip is always on, in second the LED strip is always off, in the third the LED strip is controlled by ESPHome.

My philoshophy is to use IOT devices only for either non critical home functions, or it must have a way how to use critical functions, if IOT device stops working (or the router burns out, server is down, etc).


### Parts

Brain of this operation is ESP8266, represented by Vemos D1 mini (probably clone from aliexpress).

PWM controller module - HW-523. It features optocoupler and mosfert, that should be good for 50A at 5-40V. Optocoupler should not be necessary in this circuit, and I do not believe that much to the max power claim (especially without cooling), but I plan to writch around 20W of LEDs, so it should be able to do without issue.

3 way switch, ON - OFF - ON. Diameter of the shank is 12mm.

7805 voltage regulator. There are modules for voltage regulation to 5V on the chineese sites, but I had this on hand. It does not have cooling, because it powers only ESP8266, and it consumes almost nothing.

All of this was connected on random breadboard. 

PS: Goal of this repository is for me to remember how I have done it, if I want to replicate (or repair) it in the future. That is why instructions are not written for general public :)
