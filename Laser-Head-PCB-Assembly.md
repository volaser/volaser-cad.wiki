## Bill of Materials
Assembling the Winch PCB will require the following parts:

* [Laser Head PCB](https://github.com/volaser/volaser-cad/tree/master/volaser-pcb)
* [SparkFun ESP32 Thing microcontroller](https://www.sparkfun.com/products/13907)
* [PololuA4988 Stepper Motor Driver](https://www.pololu.com/product/1182)
* [LM1117 3.3V regulator TO-220-3 package](https://www.digikey.com/product-detail/en/texas-instruments/LM1117T-3.3-NOPB/LM1117T-3.3-NOPB-ND/363593)
* [L7805 5V regulator TO-220-3 package](https://www.digikey.ch/product-detail/en/stmicroelectronics/L7805CV/497-1443-5-ND/585964)
  * A higher current regulator like the [LM1085 5V regulator TO-220-3 package](https://www.digikey.com/product-detail/en/texas-instruments/LM1085IT-5.0-NOPB/LM1085IT-5.0-NOPB-ND/363564) could be used, but be aware that the pin layout is not compatible with this PCB, so some modifications will have to be made.
  * Note the voltage difference between the 3.3V regulator and the 5V regulator. Don't get them confused!
* 2x [10uF capacitors 5mm diameter, 2mm pitch](https://www.digikey.com/product-detail/en/panasonic-electronic-components/ECE-A1HKA100I/P19476CT-ND/679888)
* 1x [0.1uF capacitors 5mm diameter, 2mm pitch]()
* 1x [0.33uF capacitors 5mm diameter, 2mm pitch]()
  * For the 0.1uF and 0.33uF capacitors, 10uF capacitors should also be fine.
* 2x [100uF capacitor 8mm diameter, 5mm pitch](https://www.digikey.com/product-detail/en/panasonic-electronic-components/EEU-EB1H101SB/P19608CT-ND/6109506)
  * for the capacitors, any size will do, but these will fit nicely into the board.


Optional (but recommended)
* 2x 2.54mm pitch 2 position through hole connectors.
  * these connectors are for the battery and switch.
* 2x 2.54mm pitch 6 position through hole connectors.
  * these are the connectors for the slipring to plug into.
* 1x 2.54mm pitch 4 position through hole connectors.
  * this is the connector for the stepper motor
* 2x Hirose DF13 4 position connectors. 
  * Example: [digikey](https://www.digikey.com/product-detail/en/hirose-electric-co-ltd/DF13-4P-1.25DSA/H2193-ND/241767) or [distrelec](https://www.distrelec.ch/en/pin-header-straight-4p-hirose-df13-4p-25dsa-20/p/14352168?q=DF13&page=8&origPos=8&origPageSize=25&simi=98.61)
  * This is to make the connection to the tfmini lasers.
This is for connectorizing the PCB, and will certainly make your life easier.
* [IPP80P03P4L-04 P Channel Mosfet, TO-220-3 package](https://www.digikey.com/products/en?keywords=IPP80P03P4L04AKSA1)
This is for reverse voltage protection, in case the batteries are put in backwards, or something.
