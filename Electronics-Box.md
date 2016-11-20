## Version 1
The original electronics box was designed around the Arduino Micro. The box could be triggered by audio input or photodiode input and had a 5V output for powering/triggering a pump. Three LEDs indicated various events.

_(Contributions from W. Bendris in Conway lab)_  

# Parts

3.5mm TRRS Pigtail Cable [(Sparkfun, Part# 11580)] (https://www.adafruit.com/products/1384) **1x**  
3.5mm TRRS Male to Male Cable [(Amazon, Part# B00MJEJ3EY)] (https://www.amazon.com/gp/product/B00MJEJ3EY/ref=od_aui_detailpages00?ie=UTF8&psc=1) **1x**  
3.5mm TRRS Male right angle to female [(Amazon, Part# B00FJEH3UW)](https://www.amazon.com/gp/product/B00FJEH3UW/ref=od_aui_detailpages00?ie=UTF8&psc=1) **1x**  
3.5mm TRRS Jack [(Sparkfun, Part# 12639)] (https://www.sparkfun.com/products/11580) **2x**  
TRS Jack [(Amazon, Part# B000ML4A2Q)] (http://www.amazon.com/3-5mm-Stereo-Panel-Mount-Jack/dp/B000ML4A2Q/ref=pd_sim_sbs_23_1?ie=UTF8&refRID=17YBJADJK0C1DW931VWX) **1x**  
LED - Basic Red 3 mm **1x**  
LED - Basic Yellow 3 mm **1x**  
LED - Basic Green 3 mm **1x**  
Photosensor [(Adafruit, Part# 1384)] (https://www.adafruit.com/products/1384) **1x**  
Arduino Micro with headers [(Adafruit, Part# 1086)] (http://www.adafruit.com/products/1086) **1x**  
180 ohm resistor **3x**  
Diode 1N4001 1A 50V [(Allied Electronics, Part# 70015967)] (http://www.alliedelec.com/hvca-1n4001/70015967/) **2x**  
NTE128 Transistor [(Allied Electronics, Part# 70214874)] (http://www.alliedelec.com/nte-electronics-inc-nte128/70214874/) **1x**  
Enclosure [(Allied Electronics, Part# 70075379)] (http://www.alliedelec.com/altech-corp-120-402/70075379/) **1x**  
Toggle Switch [(Allied Electronics, Part# 70156044)] (http://www.alliedelec.com/te-connectivity-mta106f/70156044/) **1x**  


# Diagrams
Schematic ![Schematic](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/ControlBox_v3_ArduinoMicro_schem.png)  
PCB ![PCB](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/PCB%20for%20Arduino%20Board.jpg)
Box Interior ![Box Interior](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/CompletedBox_Interior.JPG)
Box Front ![Box Front](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/CompletedBox_Front.JPG)


# Construction
1. Solder wires onto panel mounted switch and audio jack. Attach 2 resistor's in parallel to the end of the wire attached to one of the switches end pins.  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics1.JPG)  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics2.JPG)  

2. Attach the two panel mount components' black wires.  
3. Solder together the three LEDs with a common ground and a resistor in series with the green LED .
Notes: The input of the LED (colored wires) is the side with the longer pin, the ground is the side with a flattened edge on the bulb itself.  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics3.JPG)  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics4.JPG)  

4. Solder the arduino micro, surface-mount audio ports, diodes, and transistor to the PCB
Notes: You may need to cut the PCB down to size beforehand. Make sure the diodes and transistor are facing the correct directions, the PCB is marked with a notch for the transistor and a filled in side for the diodes to make this easier.  
5. Solder the LEDs to the board.  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics5.JPG)  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics6.JPG)  

6. Solder the panel mount components to the board.  
![img1](https://github.com/dicarlolab/mkturk/blob/master/hardware_v1/MTelectronics7.JPG)  
