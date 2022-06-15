The completed controller fits inside a custom 3d printed case by chris samoila (thanks for getting involved, chris). 
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/controller.jpg)
he was kind enough to send me a box of cases to test.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c2.jpg)
here's the wiring diagram. it's pretty simple.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/1.jpg)
and the schematic
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/xiao%20schematic.jpg)
i start by tinning just the gate pin of the IRLD110PBF mosfet. do not tin th esource pin yet.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c3.jpg)
then lay the 2.2k 0804 SMD resistor across the gate and source pins and solder the resistor to the gate pin. 
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c4.jpg)
now solder the other side of resistor to the source pin and then go back and reflow the solder on the gate pin.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c5.jpg)
here i've soldered a 3" long yellow wire to the gate pin and a 3" long green wire to the source pin. all wire is 26 gage stranded.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c6.jpg)
now i've flipped the mosfet over, trimmed the drain tab and soldered a black wire that's long enough to reach the solenoid. i slide heatshrink over the 3 pins and then fold the source and gate pins around the mosfet and cover the entire mosfet with heat shrink.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c7.jpg)
here i've soldered the SDA (blue) and SCL (green) wires to the 4 and 5. i've also soldered 2 white wires to the 3.3v pad. the sda, scl, and one of the 3.3v wirea are 3" and the remaining white wire is long enough to reach the solenoid.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c8.jpg)
here i've soldered the mosfet source to the xiao ground pin(note, this wire is yellow here. it was green in the photo above where i soldered it to the mosfet). i've also doubled up with a 3" black wire on the ground pad. these 4 3" wires will feed the oled display and then continue to the bmp280 sensor.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c9.jpg)
i've flipped the xiao over and soldered the gate of the mosfet to pin 3 on the xiao (note, this wire is green here it was yellow in the photo above where i soldered wires to the mosfet.)
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c10.jpg)
here i've soldered a red wire to the 1n4001 diode. this diode is required to drop the 2s lifepo voltage slightly to protect the xiao from overvoltage.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c11.jpg)
i've trimmed the other lead on the diode to about 3/8" and soldered the other side of the diode to the Vin pad on the bottom of the board. once soldered, i covered the diode with heat shrink. i've also soldered the orange wire (S.port) to pin 0, yellow wire (rc channel input) to pin 2 and a ground wire to the ground pad on the botton of the xiao. these 4 wires should be long enough to reach your receiver.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c12.jpg)
i've shortened up the ground wire that was soldered to the xiao earlier to about 1" and stripped 1/4" of the end. i've doubled up the black wire from the  xiao with another black wire that will go to the bmp280 and soldered them both to the oled display. 
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c13.jpg)
and now i've done the same with the 3.3v wire (white), sda, and scl. 
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c14.jpg)
now i've snapped the xiao into the case, bent the diode lead so it fits on the left side of the case (making room for the mosfet on the right side of the case.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c15.jpg)
and then i closed up the case and terminated the wires.
![](https://github.com/raleighcopter/my-mixture-controller/blob/main/photos/c1.jpg)
