[All embedded projects](../../README.md)

# Remotely Operated Heavy Machinery

A LabVIEW workstation controls two axes of a laser-cut crane model. Operators set servo angles with on-screen knobs or adjust them incrementally with a PlayStation 4 controller. A crane-mounted camera provides a live view of the work area.

**[Watch the crane demonstration on Google Drive](https://drive.google.com/file/d/1KUr1vVop4jp-IzI6e5CCSl9L2inYS8Ll/view)**

| Laser-cut crane prototype | LabVIEW operator panel |
| :---: | :---: |
| <img src="images/prototype.jpg" alt="Tower crane model with suspended hook and onboard electronics" width="310"> | <img src="images/front-panel.jpg" alt="Two angle knobs, mode switch, stop button and PS4 layout" width="420"> |

## System architecture

```mermaid
flowchart TD
    A[Front-panel knobs] --> C[LabVIEW mode selector]
    B[PS4 controller] -->|Bluetooth| C
    C -->|Two angles over TCP/IP| D[ESP32]
    D --> E[Servo 1]
    D --> F[Servo 2]
    G[Onboard webcam] --> H[Raspberry Pi 4 Model B]
    H --> I[Operator video view]
```

Both input modes send commands through the same TCP connection to the ESP32. A Raspberry Pi 4 handles the camera stream independently, keeping video processing off the motor controller.

## Operator controls

A toggle on the LabVIEW front panel selects the input mode. The two knobs accept whole-degree settings from 0° to 180°.

| Target | Direct setting | Increase angle | Decrease angle |
| --- | --- | --- | --- |
| Servo 1 | Knob 1 | R1 | L1 |
| Servo 2 | Knob 2 | D-pad up | D-pad down |

For example, pressing R1 increases the first target angle while leaving the second unchanged. LabVIEW sends both targets together on the next update.

## Command sequence

1. LabVIEW opens a TCP connection before entering the control loop.
2. Each iteration reads the selected inputs and formats both target angles as text.
3. The ESP32 parses the two integers and updates the servo positions.
4. The software stop button ends the loop and closes the connection.

An illustrative message for target angles of 90° and 45° is `servo1:90 servo2:45`. These values represent commands. The project report does not describe independent position measurements.

## LabVIEW implementation

Both branches produce the same two-angle message. In the first branch, the knobs supply the angles directly. In the second, the controller buttons adjust the previous values.

| Direct angle selection | Incremental controller input |
| --- | --- |
| [![LabVIEW knob logic](images/knobs.png)](images/knobs.png) | [![LabVIEW PS4 button logic](images/controller.png)](images/controller.png) |

### Onboard camera view

The Raspberry Pi displayed the webcam stream in a separate viewer during the capture shown below.

![Camera feed in the Raspberry Pi desktop viewer](images/camera.jpg)

## Findings and limitations

The main engineering challenges were communication latency and integration across LabVIEW, the ESP32 and the Raspberry Pi. End-to-end delay and positioning error were not quantified.

The stop button closes the TCP connection. The scale model has no documented test results for loss of communication or independent emergency stopping.

## Sources and figure credits

Atharva Barve, Rishikesh Asgekar, Om Agrawal and Ketki Deshmukh, *Remotely Operated Heavy Machinery*, 2025 project manuscript. Section III documents the control loop and Figures 1–4 show the system architecture, interface, LabVIEW logic and camera stream.

The prototype photograph comes from the symposium poster. The front panel, control diagrams and camera view are Figures 2, 3a, 3b and 4 of the manuscript.

This page documents the design. The original ESP32 firmware and editable LabVIEW VI are unavailable in this repository.
