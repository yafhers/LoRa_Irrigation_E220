<div align="center">

<img src="docs/banner.svg?v=1" alt="LoRa Irrigation - Soil monitoring and pump control over LoRa" width="100%">

<img src="docs/assets/badges.svg?v=1" alt="ESP32, LoRa E220, Arduino, FreeRTOS, Bluetooth, App Inventor">

</div>

---

<img src="docs/assets/h-overview.svg?v=1" alt="Overview" width="100%">

**LoRa Irrigation** is a point-to-point wireless system that monitors a plant pot and controls its water pump from a phone. Two ESP32 boards talk to each other over LoRa, and the phone talks to one of them over Bluetooth.

- **Field node.** Reads soil moisture and temperature, sends them over LoRa and switches the water pump when it receives a command.
- **Gateway node.** Receives the readings over LoRa and forwards them to the phone over Bluetooth. It also sends the app's commands back to the field node.
- **Android app.** Built with MIT App Inventor. It shows the readings and lets the user choose between manual and automatic mode and turn the pump on or off.

LoRa gives the link a long range at low power, which suits fields and rural areas where Wi-Fi or mobile coverage is not available. The Bluetooth hop only covers the last few metres to the phone.

<img src="docs/assets/h-how.svg?v=1" alt="How it works" width="100%">

<img src="docs/assets/architecture.svg?v=1" alt="LoRa Irrigation architecture, from the soil sensors to the phone and back" width="100%">

The field node reads the capacitive soil sensor and the DS18B20 probe and sends both values in a LoRa frame. The gateway decodes the frame and sends the two numbers to the phone as a line of text over Bluetooth. When the user presses a button in the app, the gateway turns it into a short command and sends it to the field node over LoRa, and the field node switches the pump.

<img src="docs/assets/h-hardware.svg?v=1" alt="Hardware" width="100%">

<p align="center">
  <img src="docs/photos/nodes-overview.jpg?v=1" alt="The two nodes on the bench, with the soil sensor, the DS18B20 probe and the pump" width="100%">
</p>

| Block | Implementation |
| --- | --- |
| Microcontroller | ESP32 dev board on each node |
| LoRa | Ebyte E220-900T22D module, UART, fixed-address mode |
| Soil moisture | Capacitive soil moisture sensor V2.0, read on the ESP32 ADC |
| Temperature | DS18B20 probe on a 1-Wire pin |
| Pump | Small DC pump switched through a relay module |
| Power | Li-ion 18650 cells and a buck converter module |
| Boards | Prototypes soldered by hand on perfboard |

### Pinout

| Signal | Field node | Gateway |
| --- | --- | --- |
| E220 UART (ESP32 UART2) | GPIO16 RX, GPIO17 TX | GPIO16 RX, GPIO17 TX |
| E220 AUX | GPIO13 | GPIO13 |
| E220 M0 | GPIO4 | GPIO4 |
| E220 M1 | GPIO18 | GPIO5 |
| Soil moisture sensor | GPIO35 (ADC) | n/a |
| DS18B20 | GPIO5 | n/a |
| Pump output | GPIO2 | GPIO2 mirrors the command (on-board LED) |

<p align="center">
  <img src="docs/photos/build-esp32.jpg?v=1" alt="ESP32 on a perfboard at the start of the build" width="49%">
  <img src="docs/photos/build-parts.jpg?v=1" alt="Perfboard with the ESP32, the 18650 holder, the relay, the buck converter and the soil sensor laid out" width="49%">
</p>

<p align="center">
  <img src="docs/photos/power-stage.jpg?v=1" alt="Perfboard with the battery holder, the relay and the buck converter soldered" width="49%">
  <img src="docs/photos/field-node.jpg?v=1" alt="Powered node with the ESP32, the relay, the buck converter and two 18650 cells" width="49%">
</p>

<img src="docs/assets/h-firmware.svg?v=1" alt="Firmware" width="100%">

Both sketches are written for the Arduino IDE with the ESP32 core. They use FreeRTOS tasks, and they need these libraries: the EByte LoRa E220 library (`LoRa_E220`), `OneWire` and `DallasTemperature` for the field node, and `BluetoothSerial` from the ESP32 core for the gateway.

| Sketch | Role | Tasks |
| --- | --- | --- |
| [`SM_Riego_LoRaTX`](code/SM_Riego_LoRaTX/SM_Riego_LoRaTX.ino) | Field node | Read sensors and send them, and receive and apply commands |
| [`SM_Riego_LoRaRX`](code/SM_Riego_LoRaRX/SM_Riego_LoRaRX.ino) | Gateway | Receive LoRa frames, send data to the phone, and read commands from the phone |

### LoRa link

Each node writes its own configuration to its E220 module at start-up, so the modules do not need to be set up beforehand.

| Parameter | Value |
| --- | --- |
| Mode | Fixed transmission, each node addresses the other directly |
| Addresses | Field node `0x004A`, gateway `0x001A` |
| Channel | 65, which the code comments give as 915.125 MHz |
| Air data rate | 2.4 kbps |
| Transmit power | 22 dBm |
| UART | 9600 baud, 8N1 |
| Sub-packet size | 200 bytes |
| LBT and RSSI | Disabled |

Two small frames travel over the link:

| Frame | Size | Fields |
| --- | --- | --- |
| Sensor data, field node to gateway | 12 bytes | Node ID `0x00F1` (2 B), reading counter (2 B), soil moisture in % (float), temperature in °C (float) |
| Command, gateway to field node | 6 bytes | Node ID (2 B), counter (2 B), command (1 B) |

The command byte is `1` for manual mode, `2` for automatic mode, `3` for pump on and `4` for pump off. The pump can only be switched on and off in manual mode.

### Sensors

- **Soil moisture.** The ADC is set to 10 bits and the reading is mapped linearly from 100 (100 %) to 820 (0 %). These two points are the calibration of the sensor used, and the result is not clamped, so values outside 0 to 100 % are possible.
- **Temperature.** The DS18B20 is read once per cycle. A reading of 0 °C or below is ignored and the last valid value is kept, which also hides read errors.
- **Cycle.** The field node reads and sends every 500 ms plus the DS18B20 conversion time.

### Bluetooth protocol

The gateway appears as `ESP32_Bluetooth_Node` and uses Bluetooth serial. Every 2 seconds it sends one text line with the latest readings, for example `45.00,23.50` (moisture, then temperature). The app sends one of four lines: `MAN`, `AUT`, `ON` or `OFF`.

<img src="docs/assets/h-app.svg?v=1" alt="Mobile app" width="100%">

The Android app is called **Sistema de Riego**. Its interface is in Spanish and it has four screens:

| Screen | What it does |
| --- | --- |
| Login | Checks the user and password against a Google Sheet, and can register a new user |
| Menu | Entry point, with the project logo, the university name and buttons to the other screens |
| Sensor | Lists the paired Bluetooth devices, connects, shows the moisture and the temperature, has the automatic and manual switch, and the pump button |
| Project description | Explains the system, with photos of the build and of the Open Day presentation |

The installable app is in [`apk`](apk/Irrigation_System_APP.apk), and the [`.aia`](apk/Irrigation_System_APP.aia) file can be imported into MIT App Inventor to edit it.

<img src="docs/assets/h-status.svg?v=1" alt="Status and next steps" width="100%">

The project is an **experimental prototype**. It works end to end on the bench, from the soil sensor to the app and back to the pump, and it was presented at the Open Day of the Universidad Nacional Mayor de San Marcos.

Known limits:

- **Automatic mode does not irrigate yet.** In automatic mode the field node switches the pump off and waits. The moisture-threshold logic is in the code but commented out.
- **No feedback from the field node.** Commands are sent once without confirmation, and the app does not receive the real state of the pump.
- **Simple login.** The login is meant for the demo and is not a secure authentication system.

Next steps:

- Enable the automatic irrigation by moisture threshold.
- Send the pump state back to the app.
- Improve the power management for field deployment.
- Add secure communication.
- Log the data in the cloud.

<img src="docs/assets/h-structure.svg?v=1" alt="Repository structure" width="100%">

```
docs/
  banner.svg      Banner
  assets/         Section headers, badges and diagram
  photos/         Prototype boards and build photos
code/
  SM_Riego_LoRaTX/   Field node firmware
  SM_Riego_LoRaRX/   Gateway firmware
apk/
  Irrigation_System_APP.apk   Installable app
  Irrigation_System_APP.aia   MIT App Inventor project
```

The firmware is distributed under the CeCILL-B licence, as stated in the headers of the source files. The rest is intended for educational and research purposes. License to be defined.

Designed and built by **Yafhers Mendoza** for Julian, as the project shown at the Open Day of the Universidad Nacional Mayor de San Marcos.

---

<div align="center">

Made by <a href="https://github.com/yafhers"><b>Yafhers Mendoza</b></a> · Electronic Engineer · FPGA · PCB Design · Embedded Systems

</div>
