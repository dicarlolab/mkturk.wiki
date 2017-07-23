We got around to making a cleaner version of the bluetooth electronics box. To review, the basic electronics needed for mkturk are a digital control signal for gating a pump. This can be achieved with a circuit that uses a transistor in series with the power supply and pump as done in [this tutorial](https://itp.nyu.edu/physcomp/labs/motors-and-transistors/using-a-transistor-to-control-high-current-loads-with-an-arduino/), except we will be putting our pump downstream of the transistor on the emitter side. A second digital line controls an indicator LED that blinks when the microcontroller powers on, when bluetooth signals are received, and when the pump is on. Note that the following circuit diagram shows an arduino when in reality a blenano module is used for control input via bluetooth and digital output to pump.  

![Basic Circuit](https://github.com/dicarlolab/mkturk/blob/master/images/Basic%20Pump%20Circuit%20Diagram.jpg)  

This circuit only takes a few minutes to wire up on a breadboard. A quick and easy way to go from a breadboard to a compact solution is to use [this protoboard](https://www.adafruit.com/products/571) which is a PCB version of a breadboard.   

### Parts
Adafruit Perma-Proto Half-sized Breadboard PCB 3-pack [(Adafruit, Part# 571)](https://www.adafruit.com/products/571) **1x**  
RedBearLab BLE Nano + MK20 USB nRF51822 [(Sparkfun, Part# WRL-14071)](https://www.sparkfun.com/products/14071) **1x**  
Altech enclosure 3.7"x2.56"x2.24", clear lid [(Allied Electronics, Part# 70074464)](http://www.alliedelec.com/altech-corp-111-002/70074464/) **1x**  
  
LED 5mm assorted 20-pack [(Sparkfun, Part# 12062)](https://www.sparkfun.com/products/12062) **1x**  
Diode 1N4001 1A 50V [(Allied Electronics, Part# 70015967)] (http://www.alliedelec.com/hvca-1n4001/70015967/) **2x**  
NTE128 Transistor [(Allied Electronics, Part# 70214874)] (http://www.alliedelec.com/nte-electronics-inc-nte128/70214874/) **1x**  
  
Adafruit micro-usb-b female breakout [(Amazon, Part# B00KLDPZVU)](https://www.amazon.com/Adafruit-USB-Micro-B-Breakout-Board/dp/B00KLDPZVU/ref=sr_1_1?ie=UTF8&qid=1478037540&sr=8-1&keywords=microusb+breakout)  
Jameco DC female jack Breadboard male 10-pack [(Amazon, Part# B00R5C9AQQ)](https://www.amazon.com/2-1mm-Breadboard-Male-Power-Jack/dp/B00R5C9AQQ/ref=sr_1_17?ie=UTF8&qid=1486564336&sr=8-17-spons&keywords=dc+barrel+jack+breadboard&psc=1) **1x**  
Toggle Switch [(Allied Electronics, Part# 70156044)] (http://www.alliedelec.com/te-connectivity-mta106f/70156044/) **1x**  
DC Power Cable Male, 5.5/2.1mm [(Amazon, Part# B0054D80LE)](https://www.amazon.com/iMBAPrice-iMBA-CCTV-PGTM-10-Security-Camera-Pigtail/dp/B0054D80LE/) **1x**  

Female-to-Female Jumper Wires 4-inch & 8-inch [(Amazon, Part# B01L5ULRUA)](https://www.amazon.com/dp/B01L5ULRUA?psc=1)  
Male-to-Female Jumper Wires 4-inch & 8-inch [(Amazon, Part# B01L5UKAPI)](https://www.amazon.com/GenBasic-Female-Solderless-Breadboard-Prototyping/dp/B01L5UKAPI/ref=pd_sim_147_1?_encoding=UTF8&pd_rd_i=B01L5UKAPI&pd_rd_r=ZWMJPR69E598JG6Q36S8&pd_rd_w=n7y6y&pd_rd_wg=rlaST&psc=1&refRID=ZWMJPR69E598JG6Q36S8)  
Male & Female Header Socket Row Strip [(Amazon, Part# B019WOPOHI](https://www.amazon.com/C-J-SHOP-2-54mm-Connector-Arduino/dp/B019WOPOHI/ref=sr_1_4?s=electronics&ie=UTF8&qid=1484315018&sr=1-4&keywords=header+pins)  



### Assembly
Since the protoboards are nicely labeled, it's basically paint (solder) by numbers to make more of these. This is our medium term, small scale solution. For making more than a couple of these, a PCB is eventually desired. The advantage of this protoboard implementation is that it is more flexible if you want to change anything or add components. As you'll see, there is lots of extra space left on the board should we want to add more sensors or actuators in the future.  

Rows 1-6: BLE Nano  
Row 7: Digital Line from Nano Pin 29  
Rows 7-8: 180ohm resistor  
Rows 8-9: Photodiode  
Rows 9-13: MicroUSB-b Connector (row 9=ground, row 13=5V)  
Row 17,13: Diode  
Row 15,17: Diode  
Row 13: Transistor C(ollector)  
Row 14: Transistor B(ase)  
Row 16: Transistor E(mitter)  
Row 14: Header for Digital Line from Nano Pin 28  
Row 17: Positive, rear Pin of DC Jack (cut PCB trace to isolate negative, front pin of DC jack. Negative, front pin needs to be tied to row 15 needs to be tied to ground)  
Row 13,18: Toggle Switch  
Rows 16-18 are soldered together underneath the board to make a junction  
And don't forget to power the Nano on rows 1-2 on the other side of the board!  


Protoboard is cut to fit in a 2.5" box ![00_Protoboard cut to box](https://github.com/dicarlolab/mkturk/blob/master/images/00_cut%20protoboard%20to%20fit%20in%20box.jpg)  

Right angle pins are added to the digital gold pads of the ble nano. Headers for easy insertion and removal of the nano are added to the protoboard ![nano header](https://github.com/dicarlolab/mkturk/blob/master/images/01_headers%20for%20nano1.jpg)  

An LED is placed to receive a control signal from the nano ![add led](https://github.com/dicarlolab/mkturk/blob/master/images/01_headers%20for%20nano2.jpg)  

Solder top of pins for micro-usb connector ![add micro-usb](https://github.com/dicarlolab/mkturk/blob/master/images/02_usb%20connector%20top%20solder.jpg)  

Location of microusb connector on protoboard. Only 5V and ground pins are used. Resistor for LED has been added ![micro-usb on protoboard](https://github.com/dicarlolab/mkturk/blob/master/images/03_usb%20connector%20to%20board%20plus%20resistor.jpg)  

Add diodes and transistor ![add transistor](https://github.com/dicarlolab/mkturk/blob/master/images/04_add%20diodes%20and%20transistor.jpg)  
  
The diodes connected in way that saves space around the layouts for the usb & dc connectors ![add diodes](https://github.com/dicarlolab/mkturk/blob/master/images/04_add%20diodes%20and%20transistor2.jpg)  

Add DC jack. Note that front center pin and back center pin are signal and ground,respectively. Lateral pin is shield. On the underside of the protoboard, the lead from power needs to be cut and separated from the other holes in that row. ![dc connector](https://github.com/dicarlolab/mkturk/blob/master/images/05_add%20DC%20jack.jpg)  

A toggle switch is added that goes straight from 5V to the pump +terminal. ![toggle switch](https://github.com/dicarlolab/mkturk/blob/master/images/06_add%20switch.jpg)  

What the underside of the board looks like after all is said and done ![board underside](https://github.com/dicarlolab/mkturk/blob/master/images/07_underside%20of%20board.jpg)  
