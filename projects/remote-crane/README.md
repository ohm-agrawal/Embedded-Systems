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
2. On each iteration, LabVIEW reads the selected inputs and sends both target angles as a text message.
3. The ESP32 parses the two integers and updates the servo positions.
4. The software stop button ends the loop and closes the connection.

For example, `servo1:90 servo2:45` sets the target angles to 90° and 45°, respectively. The project report does not describe independent position measurements.

## LabVIEW implementation

Both branches produce the same two-angle message. In the first branch, the knobs supply the angles directly. In the second, the controller buttons adjust the previous values.

| Direct angle selection | Incremental controller input |
| --- | --- |
| [![LabVIEW knob logic](images/knobs.png)](images/knobs.png) | [![LabVIEW PS4 button logic](images/controller.png)](images/controller.png) |

### Onboard camera view

The screenshot below shows the live webcam feed in a separate viewer on the Raspberry Pi desktop.

![Camera feed in the Raspberry Pi desktop viewer](images/camera.jpg)

## Findings and limitations

The main engineering challenges are managing communication latency and integrating LabVIEW with the ESP32 and Raspberry Pi. The project report provides no measurements of end-to-end delay or positioning error.

The stop button closes the TCP connection. The report does not document how the model responds to a connection loss or whether an independent emergency stop works.

## Publication

*Remotely Operated Heavy Machinery* — Conference manuscript, 2025.  
4th International Conference on Distributed Computing and Electrical Circuits and Electronics (ICDCECE).
