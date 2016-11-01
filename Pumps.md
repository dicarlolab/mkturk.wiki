For the mkturk hardware, we exclusively use pumps for fluid delivery even though traditionally valves have been used. The advantage of a pump system over a gravity-fed valve line is that pumps provide a ~fixed displacement of fluid even when the water source is at or below the level of the output port. In a gravity fed system, the water supply often has to be held at a certain height to achieve a desired flow which was not ideal for mkturk where everything needed to be compact and robust to variance across configurations.  
  
However, there are a number of parameters to consider in choosing pumps (see list of pumps below for examples):  

## Pump Specifications ##
###Pump mechanism  
peristaltic, centrifugal, diaphragm...[Centrifugal pumps](https://www.youtube.com/watch?v=BaEHVpKc-1Q) use a rotating impeller that looks like a fan to create a vacuum in order to move fluid; think aquarium pumps. [Peristaltic pumps](https://en.wikipedia.org/wiki/Peristaltic_pump) are positive displacement pumps that use a rotating gear or rotor to move fluid and then pinch the compressible tube. [Diaphragm pumps](https://www.youtube.com/watch?v=2E1km-qDkqc) are also positive displacement pumps but use a chamber where the movement of a diaphragm displaces water through simple valve system.
  
###Power consumption  
Power is an important consideration for a low power, battery-operated system. Many pumps will rely on 12V DC, but we sought low power pumps (<1 Watt) that used 3-5V DC and drew <200 mA so that they would work with USB power (5V, up to 500mA). This is where piezoelectric mechanisms stand out as they are very power efficient. The Takasago 7mL/min pump draws ~0.1 W. By comparison, the most efficient, non-piezoelectric pumps that we have used draw 0.5-1.5 W.
  
###Self priming  
This is an important consideration for a portable system where you would like to be able to start up and have the fluid line working even after changing out the fluid supply. Reduces number of components if pump is self priming. Self-priming pumps work by moving an air-water mixture which means that some water needs to be in the casing. Peristaltic and diaphragm pumps can be self-priming while only submersible centrifugal pumps are self-priming.   
  
###Valve system  
Some pumps are valveless and allow free flow in both directions. For example, the tcs submersible M100 is of this type. One way to prevent backflow is to put a check valve downstream so that flow if prevented in the reverse direction. Check valves have a cracking pressure that your pump would need to overcome to push fluid downstream. However, obtaining the right check valve and one that is robust introduces a layer of complexity. Rather, one could choose a peristaltic pump. The adafruit peristaltic prevents flow in either direction by pinching the tube when no fluid is being actively displaced. This is not true of all peristaltics as the Takasago RP-Q1 did allow some flow, though attenuated, in both directions. Diaphragm pumps have valves that close, but if the back pressure or forward pressure are enough from the weight of the fluid column, these valves can be made to open. Therefore, it is best practice to always test your particular pump and fluid circuit configuration to see what direction fluid flows when the pump is not in operation. Our final solution for the Takasago piezoelectric which has flexible valves was to adjust its height until it was in the plane of the output (this pump was originally designed for "on the table" microfluidics). On the other hand, the tcs diaphragm pumps have strong enough valves to prevent backflow, so we place the water source below the level of the output.
  
###Flow rate  

  
###Flow continuity  
###Minimum drop size (tubing + mechanism)  
  
  
## Example Pumps  
**Peristaltic** [Adafruit Peristaltic Liquid Pump (ID 1150)](https://www.adafruit.com/product/1150)  
**Peristaltic** [Takasago RP-Q1](http://www.takasago-fluidics.com/products_pump/transfer/RP-Q1/)  
**Centrifugal** [TCS Micropumps M100-Submersible-E](http://www.micropumps.co.uk/TCSM100range.htm)  
**Diaphragm** [TCS Micropumps D250S-L](http://www.micropumps.co.uk/TCSD200Lrange.htm)  
**Diaphragm - piezoelectric** [Takasago SDMP306D](http://www.takasago-fluidics.com/products_pump/transfer/SDMP_D/)

