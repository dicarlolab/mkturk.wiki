### Brief Background
Compared to a system app, a web app is limited in interfacing with external hardware. However, new APIs are emerging that allow the browser to communicate with external devices. Web Bluetooth is one example, and WebUSB are another example. mkturk has implementations of both for sending a signal to trigger an external device and receiving messages from the device, and you can choose which communication technology (bluetooth or USB) serves your hardware needs.

### Web Bluetooth versus WebUSB
Both BLE (bluetooth low energy) and USB are proven connection technologies that are universally available on almost all devices. Either can be used if all you need is to send small amounts of information (bytes), infrequently (100 ms). For high bandwidth applications (data size or speed), WebUSB is recommended. Here are the pros & cons of both platforms:

* Supported Devices:





autoconnect (ble: turn on device bluetooth + manual ble device selection)

disconnect less likely

connect multiple devices simultaneously

can choose from different transfer types (size, speed, control)

?10ms roundtrip (ble: 100 ms)

http://projectsfromtech.blogspot.com/2013/09/combine-2-bytes-into-int-on-arduino.html
http://forum.arduino.cc/index.php?topic=396450.0