See the individual guides for conceptual and technical information on the hardware aspects of the behavioral system (pumps, display screens, bluetooth & usb, electronics & circuit). These guides are intended to help users make informed decisions on the type of hardware that best suits their application. The recommendation below is specific to one of our most recent implemented systems and, much like the code, is only meant to serve as a working starting point. We encourage you to purchase any of these items and try them before committing to a particular implementation.

### Touchscreen - [Google Pixel C](https://www.android.com/tablets/pixel-c/)
The touchscreen is the centerpiece of the system; it takes user touches as input, outputs the stimuli (audio/video), and communicates wirelessly with the cloud for the data storage.
There are a number of factors to consider in choosing a tablet including the screen dpi, the touch sensitivity, the OS, the locations of ports and home screen buttons, the type of power connector, and of course, cost.
We chose the Pixel C not only because it uses android and runs the chrome browser but because, as a google device, it receives the latest android OS updates automatically (unlike Samsung tablets). In addition, the pixel C has a USB type-C port which allows both charging (with USB battery pack) and communication (with arduino).
The Pixel C has 308 dpi which is above average for a tablet, and we like that there are no physical home screen buttons on the screen face that we would have to cover up or inadvertently touch. Also, the USB port and power button are placed toward one end which works for our current configuration. The drawbacks of the Pixel C are that it is expensive and now no longer made by Google. Viable alternatives include the [Samsung Galaxy Tab S3](http://www.samsung.com/global/galaxy/galaxy-tab-s3/) and the [Asus ZenPad 3S 10](https://www.asus.com/us/Tablets/ASUS-ZenPad-3S-10-Z500M/).

### Pump - [Takasago SDMP306D](http://www.takasago-fluidics.com/products_pump/transfer/SDMP_D/) or [TCS Micropumps D250S-L](http://www.micropumps.co.uk/TCSD200Lrange.htm) 
The Takasago piezoelectric pumps run smoothly and quietly and provide a continuously controllable volume output. Because they are piezoelectric, they are low power (~0.1W) but can only do flow rates up to 7mL/min. For larger flow rates, we recommend the TCS diaphragm pumps which aren't as continuously controllable but are quite powerful while still being fairly low power (1.8W).

### Microcontroller - [Arduino Leonardo](https://store.arduino.cc/usa/arduino-leonardo-with-headers)
The Leonardo contains more digital and analog IO than typically needed for a behavioral system, but at the same time, the larger form factor (as compared to the nano) allows more freedom to expand inputs in the future. Furthermore, a bonus is that the Leonardo draws enough power to keep most USB batteries from shutting off even if they have an auto shut-off circuit, which most do. The smaller arduino nano and redbearlabs nano would often lead to the battery shutting off when the tablet was charged when in reality the battery is needed to power the low power microcontroller. Regardless, an arduino device is recommended in general, since arduino is now integrated with the webusb api. 

### USB Battery Pack - [Yoobao 20000mAH Battery](https://www.amazon.com/Yoobao-P20000L-20000mAh-Portable-External/dp/B074J13HL4/ref=sr_1_3?ie=UTF8&qid=1518208481&sr=8-3&keywords=yoobao+20000mAh+charger+bank)
There are many USB battery packs out there. We simply liked this one because it has a digital display of remaining battery life and has both micro-usb and usb-c ports. We estimate that 20000mAH is about the size needed for a full charge of a 9-10" sized tablet.



