We got around to making a cleaner version of the bluetooth electronics box. To review, the basic electronics needed for mkturk are a digital control signal for gating a pump. This can be achieved with a circuit that uses a transistor in series with the power supply and pump as done in [this tutorial](https://itp.nyu.edu/physcomp/labs/motors-and-transistors/using-a-transistor-to-control-high-current-loads-with-an-arduino/), although we will put our pump downstream of the transistor to protect it from any current when not in use. A second digital line controls an indicator LED that blinks when the microcontroller powers on, when bluetooth signals are received, and when the pump is on.  

![Basic Circuit](https://github.com/dicarlolab/mkturk/blob/master/images/Basic%20Pump%20Circuit%20Diagram.jpg)  

This circuit only takes a few minutes to wire up on a breadboard. A quick and easy way to go from a breadboard to a compact solution is to use [this protoboard](https://www.adafruit.com/products/571) which is a PCB version of a breadboard.   

### Assembly
Since the protoboards are nicely labeled, it's basically paint (solder) by numbers to make more of these. This is our medium term, small scale solution. For making more than a couple of these, a PCB is eventually desired. The advantage of this protoboard implementation is that it is more flexible if you want to change anything or add components. As you'll see, there is lots of extra space left on the board should we want to add more sensors or actuators in the future.  

Protoboard is cut to fit in a 2.5" box ![00_Protoboard cut to box](https://github.com/dicarlolab/mkturk/blob/master/images/00_cut%20protoboard%20to%20fit%20in%20box.jpg)  

Right angle pins are added to the digital gold pads of the ble nano. Headers for easy insertion and removal of the nano are added to the protoboard ![nano header](https://github.com/dicarlolab/mkturk/blob/master/images/01_headers%20for%20nano1.jpg)  

An LED is placed to receive a control signal from the nano ![add led](https://github.com/dicarlolab/mkturk/blob/master/images/01_headers%20for%20nano2.jpg)  

Solder top of pins for micro-usb connector ![add micro-usb](https://github.com/dicarlolab/mkturk/blob/master/images/02_usb%20connector%20top%20solder.jpg)  

Location of microusb connector on protoboard. Only 5V and ground pins are used. Resistor for LED has been added ![micro-usb on protoboard](https://github.com/dicarlolab/mkturk/blob/master/images/03_usb%20connector%20to%20board%20plus%20resistor.jpg)  

Add diodes and transistor ![add transistor](https://github.com/dicarlolab/mkturk/blob/master/images/04_add%20diodes%20and%20transistor.jpg)  
  
The diodes connected in way that saves space around the layouts for the usb & dc connectors ![add diodes](https://github.com/dicarlolab/mkturk/blob/master/images/04_add%20diodes%20and%20transistor2.jpg)  

Add DC jack. Note that front center pin and back center pin are signal and ground,respectively. Lateral pin is shield. On the underside of the protoboard, the lead from power needs to be cut and separated from the other holes in that row. ![dc connector](https://github.com/dicarlolab/mkturk/blob/master/images/05_add%20DC%20jack.jpg)  

A toggle switch is added that goes straight from 5V to the pump +terminal. ![toggle switch](https://github.com/dicarlolab/mkturk/blob/master/images/06_add%20switch.jpg)  
