## Bill of Materials
Assembling the Winch PCB will require the following parts:

* [Winch PCB](https://github.com/volaser/volaser-cad/tree/master/winch-pcb)
* [SparkFun ESP32 Thing microcontroller](https://www.sparkfun.com/products/13907)
* [SparkFun TB6612FNG motor driver breakout board](https://www.sparkfun.com/products/14451)
* [LM1117 3.3V regulator TO-220-3 package](https://www.digikey.com/product-detail/en/texas-instruments/LM1117T-3.3-NOPB/LM1117T-3.3-NOPB-ND/363593)
* 2x [10uF capacitors 5mm diameter, 2mm pitch](https://www.digikey.com/product-detail/en/panasonic-electronic-components/ECE-A1HKA100I/P19476CT-ND/679888)
* 1x [100uF capacitor 8mm diameter, 5mm pitch](https://www.digikey.com/product-detail/en/panasonic-electronic-components/EEU-EB1H101SB/P19608CT-ND/6109506)
  * for the capacitors, any size will do, but these will fit nicely into the board.

Optional (but recommended)
* 3x 2.54mm pitch 2 position through hole connectors. Examples:
  * https://www.dfrobot.com/product-828.html
  * https://www.digikey.com/product-detail/en/te-connectivity-amp-connectors/640456-2/A1921-ND/109003
This is for connectorizing the PCB, and will certainly make your life easier.
* [IPP80P03P4L-04 P Channel Mosfet, TO-220-3 package](https://www.digikey.com/products/en?keywords=IPP80P03P4L04AKSA1)
This is for reverse voltage protection, in case the batteries are put in backwards, or something.

## Soldering Instructions
1. Solder the voltage regulator. Place the three prongs through the PCB, and bend until the heatsink touches the PCB.
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_voltage_regulator.jpg)
2. Solder the capacitors. Electrolytic capacitors are polar, which means they must be placed into the PCB with the correct orientation, otherwise they will explode. Make sure the polarity is correct. 
The capacitor has a negative and a positive lead. The negative lead is typically shorter, and often there is a + and - sign somewhere on the capacitor denoting the polarity. These should match with the + and - silkscreen on the board. The negative side of each capacitor on the PCB is colored in white for extra clarity. Place the three capacitors in and solder on the reverse side.
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_capacitors.jpg)
3. If you are soldering in connectors, this is a good time to do it. Otherwise you can solder wires directly into the holes for the connectors at the positions labelled "switch", "motor", and "battery".
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_pcb_connectors.jpg)
4. If you are using the optional Mosfet, place this in next to the voltage regulator. This should be similar to the voltage regulator - bend each of the three leads so that the package can lie flat against the PCB, and solder in. If you are going to skip the Mosfet, you must solder the middle hole and the rightmost hole (closest to the voltage regulator) together. This can be done with a piece of wire, or one of the leads from the capacitor that you clipped off. These should be the two holes with round pads. Ignore the hole with the square pad.
5. Solder in the microcontroller and the motor driver. First solder in the two rows of pin headers. It's useful to use the microcontroller board to keep the pin header straight.
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_headers.jpg)
Once the pin headers are in, solder the microcontroller to the pin headers in the orientation matching the labeling on the silkscreen of the PCB. It's best to solder one pin in each corner such that the boards are flat and level, and then go in afterwards and solder the remaining pins.
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_microcontroller.jpg)
6. Solder in the [in headers for the TB6612FNG motor driver, followed by the motor driver itself. The orientation of the motor driver should match the labels on the silkscreen.
7. Connectorize the battery pack, the motor, and the switch. The orientation of the switch does not matter, but the orientation of the wires in the connector for the battery and the motor do matter. The square pin on the PCB for each connector corresponds to the positive voltage. On the battery pack, the positive voltage is usually the one with the red wire, but you can also check to make sure it leads to the + side of the batteries when you place them in. The orientation of the wires for the motor is only a little important, as getting these reversed will just reverse the direction of the motor.
![](https://github.com/volaser/volaser-cad/blob/master/images/winch_connectors.jpg)
8. Finally, program the microcontroller with the firmware at https://github.com/volaser/volaser-firmware/tree/master/MotorController, using the instructions at https://github.com/volaser/volaser-firmware




