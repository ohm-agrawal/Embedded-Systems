[All embedded projects](../../README.md)

# Smoke and intrusion monitoring system

Two independent prototypes use LabVIEW to display sensor readings and alarm states. The intrusion monitor detects an object near an infrared sensor. The smoke monitor tracks changes in the analogue output of an MQ-2 sensor.

| Function | Intrusion monitor | Smoke monitor |
| --- | --- | --- |
| Controller | NodeMCU ESP8266 | Arduino |
| Sensor | Infrared proximity sensor | MQ-2 gas and smoke sensor |
| LabVIEW connection | TCP port 8000 | NI-VISA serial at 9600 baud |
| Indicator turns on when | The received value equals 0 | The received value exceeds 103 |

## Intrusion monitor

The ESP8266 reads the infrared sensor and drives a red LED and buzzer for local alerts. LabVIEW opens a TCP connection to the configured address, sends a request and reads a one-byte response. It converts the response to a number and checks whether it equals zero.

| Detection area clear | Hand near the sensor |
| :---: | :---: |
| ![Bench setup with the external red LED off](images/ir-idle.jpg) | ![Hand above the sensor with the red LED on](images/ir-active.jpg) |

The two views show the change in the external LED and the LabVIEW indicator as a hand enters the detection area. The sensor detects proximity. It cannot determine whether a person has permission to enter.

### LabVIEW interface

| Front panel | TCP communication and alarm logic |
| :---: | :---: |
| [![Address, request, IR chart and status indicator](images/ir-panel.png)](images/ir-panel.png) | [![TCP read and write loop with a comparison to zero](images/ir-logic.png)](images/ir-logic.png) |

## Smoke monitor

The Arduino converts the MQ-2 output voltage into a digital reading. LabVIEW opens the serial port, sends the character `G` and checks for incoming bytes. When data arrives, it converts the response to an integer, updates the chart and compares the reading with the threshold.

| Arduino and MQ-2 assembly | Live sensor display |
| :---: | :---: |
| ![MQ-2 module on a breadboard connected to an Arduino](images/mq2-bench.jpg) | ![LabVIEW displays a reading of 140 and an illuminated indicator](images/mq2-panel.png) |

The front panel shows **140**. This exceeds the configured threshold of **103**, so the green Boolean indicator lights up. Its colour indicates that the comparison is true. It does not indicate air quality.

![LabVIEW serial configuration, byte check, numeric conversion and threshold comparison](images/mq2-logic.png)

## Test limits

The screenshots document the response of each interface under bench conditions. The MQ-2 values are raw readings with no documented conversion to gas concentration. The project records do not establish detection range, response time or false alarm rates. The prototypes demonstrate monitoring logic only.
