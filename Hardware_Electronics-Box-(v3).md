## Background
v1 - The first electronics box was built around the arduino nano and received commands from the audio port of the tablet 

v2 - The second electronics box was built around the redbearlabs nano and received commands via bluetooth low energy

v3 - This iteration of the electronics box returns to an arduino controller, this time the Leonardo, and communicates with the tablet using serial over usb

The latest electronics box is slightly larger than the previous versions but is also meant to have more flexibility by using the Arduino Leonardo. A PCB shield interfaces with the arduino and breaks out a couple analog lines (for interfacing sensors such as photodiodes) as well as a serial line (for rfid). The headers allow flexible testing on the remaining arduino pins. The pump circuit is the same as the original electronics including a prime toggle switch.

## PCB
The PCB was made in [Eagle](https://www.autodesk.com/products/eagle/overview) (free for academics) and produced by [oshpark](www.oshpark.com).
Sparkfun has a number of useful tutorials for basic PCB design. Particularly relevant:
- [installing eagle](https://learn.sparkfun.com/tutorials/how-to-install-and-setup-eagle)
- [schematic in eagle](https://learn.sparkfun.com/tutorials/using-eagle-schematic)
- [board layout in eagle](https://learn.sparkfun.com/tutorials/using-eagle-board-layout)

Once you have made the board, you can simply upload the .brd file to manufacture at oshpark in runs of 3,6,9,etc. Oshpark has fairly quick turnaround so that you should receive your boards in a week.

Here is the simple arduino leonardo shield that is the current design. A lot of the components were pulled from the sparkfun or adafruit libraries for eagle. This design uses a full copper ground plane on the top side of the board.

![EAGLE SCHEMATIC](https://drive.google.com/file/d/1q8_3IEq7-3xarYyW64sjuvrlzixdpaTq/view?usp=sharing)

![EAGLE BOARD](https://drive.google.com/file/d/1tWavyJcWjKhS_IRvfq5KzyI1lcmd8M9d/view?usp=sharing)

![OSHPARK TOP](https://drive.google.com/open?id=1tHWr88ELoqJOLUC-f0sUj8kdPTw4iTn8)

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

### PCB ASSEMBLY
The best way to start is to attach the arduino headers first. Place the board upside down resting on the headers and solder on the bottom side of the board. As long as you pay attention to make sure the 4 headers are aligned before soldering, you should get a good fit of the shield to the Arduino. The same trick can be used to solder the 3 pin jumpers for 5V, 3V, and ground. You can insert them into the board and turn upside down, align, then solder.

![adding stackable headers](https://drive.google.com/file/d/1c35DNOPHUDAzuAZxEXAnDxgltlTWV7zH/view?usp=sharing)

Add the USB connectors next, that way you have full access to soldering their small terminals before adding other components.

![adding USB connectors](https://drive.google.com/file/d/1e3OZJxyH-NGiPzCxFDtD5GWGTfSDyAcs/view?usp=sharing)

Once the USB connectors are done, you can add the remaining components in any order you choose holding the DC jack to the penultimate step and the tall toggle switch to be the last component added.

![adding remaining components except DC jack and toggle switch](https://drive.google.com/file/d/1qpoCRYNhv5j0eO8DlRX2pPC78ZmI2eKr/view?usp=sharing)

![completed boards](https://drive.google.com/open?id=1EA18Jr4ZIc8eEeMT3kbxs4aRx5xN_nBW)

Once you have completed the board, program the arduino, and add it to your mkturk system. Here is what that looks like:

![complete system](https://drive.google.com/file/d/1wulwiI3kcztLuxif-Eu8182TxUhYmUmc/view?usp=sharing)

### Arduino Code
This is a working example only and is subject to change. See the code repository for latest code.

```C
#include <WebUSB.h>

WebUSB WebUSBSerial(1, "webusb.github.io/arduino/demos");

#define Serial WebUSBSerial

// Example 3 - Receive with start- and end-markers

const byte numChars = 32;
char receivedChars[numChars];
boolean newData = false;
const int pumpPIN=13;
int pumpdur;

void setup() {
  pinMode(pumpPIN, OUTPUT);
  while (!Serial) {
    ;
  }
  Serial.begin(9600);
  Serial.println("<Arduino is ready> Sketch begins \r\n>");
  Serial.flush();
}

void loop() {
    recvWithStartEndMarkers();
    showNewData();
    turnOnPump();
}

void recvWithStartEndMarkers() {
    static boolean recvInProgress = false;
    static byte ndx = 0;
    char startMarker = '<';
    char endMarker = '>';
    char rc;
 
    while (Serial && Serial.available() > 0 && newData == false) {
        rc = Serial.read();

        if (recvInProgress == true) {
            if (rc != endMarker) {
                receivedChars[ndx] = rc;
                ndx++;
                if (ndx >= numChars) {
                    ndx = numChars - 1;
                }
            }
            else {
                receivedChars[ndx] = '\0'; // terminate the string
                recvInProgress = false;
                ndx = 0;
                newData = true;
            }
        }

        else if (rc == startMarker) {
            recvInProgress = true;
        }
    }
}

void showNewData() {
    if (newData == true) {
        Serial.print("This just in ... ");
        Serial.println(receivedChars);
        Serial.flush();
    }
}

void turnOnPump() {
  if (newData == true) {
    pumpdur = atoi(receivedChars);
    digitalWrite(pumpPIN,HIGH);
    delay(pumpdur);
    digitalWrite(pumpPIN,LOW);
    newData = false;
    
    Serial.print("Pump triggered, dur=");
    Serial.print(pumpdur);
    Serial.flush();
  }
}
```


### 3D Printed Enclosure



https://playground.arduino.cc/Code/ID12

http://bildr.org/2011/02/rfid-arduino/

http://www.instructables.com/id/Reading-RFID-Tags-with-an-Arduino/

https://learn.sparkfun.com/tutorials/sparkfun-rfid-starter-kit-hookup-guide
  
https://www.arduino.cc/en/Tutorial/SoftwareSerialExample