The second generation of the electronics box relies on bluetooth smart communication to the tablet instead of receiving signals from the tablet's audio. This wireless solution was implemented in collaboration with S. Ohayon in the DiCarlo group. We used the [RedBearLabs Blenano](http://redbearlab.com/blenano/) for the controller. This can be piggybacked on the first generation electronics box (photo below) or if you are starting from scratch, you can make a small, simple box that just has a pump out + prime switch especially if you don't need the functionality (audio input, photodiode input) of the first generation box. If you want a more flexible setup, we recommend going with the larger [Sparkfun board built around the nRF52832 chip](https://www.sparkfun.com/products/13990) or the [arduino primo] (http://www.arduino.org/products/boards/arduino-primo) (available in 2017) which have more breakouts.

# Parts
RedBearLab BLE Nano + MK20 USB nRF51822 [(Sparkfun, Part# WRL-14071)](https://www.sparkfun.com/products/14071) **1x**  
microB USB Breakout Female [(Sparkfun, Part# BOB-12035)](https://www.sparkfun.com/products/12035) **1x**  
uxcell Waterproof plastic junction box [(Amazon, Part# B00O9Y633G)](https://www.amazon.com/uxcell-Waterproof-Electric-Junction-2-3x1-4-Inches/dp/B00O9Y633G/ref=sr_1_2?ie=UTF8&qid=1479738036&sr=8-2&keywords=Waterproof+Plastic+Electric+Project+Case+Junction+Box) **1x, comes with 5 boxes**  
DC Power Cable Male, 5.5/2.1mm [(Amazon, Part# B0054D80LE)](https://www.amazon.com/iMBAPrice-iMBA-CCTV-PGTM-10-Security-Camera-Pigtail/dp/B0054D80LE/) **1x**  
uxcell DC female jack PCB Mount [(Amazon, Part# B00HG8AYY6)](https://www.amazon.com/uxcell-DC005-2-1mmx5-5mm-Female-Socket/dp/B00HG8AYY6/ref=sr_1_6?s=pc&ie=UTF8&qid=1479738596&sr=1-6&keywords=dc+jack) **1x**  
LED - Basic Red 3 mm **1x**  
LED - Basic Yellow 3 mm **1x**  
LED - Basic Green 3 mm **1x**  
Diode 1N4001 1A 50V [(Allied Electronics, Part# 70015967)] (http://www.alliedelec.com/hvca-1n4001/70015967/) **2x**  
NTE128 Transistor [(Allied Electronics, Part# 70214874)] (http://www.alliedelec.com/nte-electronics-inc-nte128/70214874/) **1x**  
Toggle Switch [(Allied Electronics, Part# 70156044)] (http://www.alliedelec.com/te-connectivity-mta106f/70156044/) **1x**  

# Photos
BLE Nano on mk20 programmer ![nano+mk20](https://github.com/dicarlolab/mkturk/blob/master/archive/hardware_v1/BLENano%2BMK20.jpg)  

BLE Nano with header pins for connection +3.3V power (orange), ground (black), P0_28 pump trigger (brown), P0_29 connection status LED (yellow) ![nano+connections top](https://github.com/dicarlolab/mkturk/blob/master/archive/hardware_v1/BLENano_topside.png) ![nano+connections](https://github.com/dicarlolab/mkturk/blob/master/archive/hardware_v1/BLENano_connections.jpg)

Piggyback ble nano on arduino micro in generation 1 box ![nano+micro](https://github.com/dicarlolab/mkturk/blob/master/archive/hardware_v1/CompletedBox_plusBLE.JPG)  
  
Simple box for just the ble nano ![nano box](https://github.com/dicarlolab/mkturk/blob/master/archive/hardware_v1/BLENano_simplebox.png)  

