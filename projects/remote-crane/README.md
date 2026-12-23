[All embedded projects](../../README.md)

# Remotely Operated Heavy Machinery

**Final-year team project · Electronics and Telecommunication Engineering · NMIMS Mumbai**

Our team built a laser-cut crane model that an operator could control from a LabVIEW workstation. The operator could set two servo angles directly with on-screen knobs or adjust them incrementally with a PlayStation 4 controller. A crane-mounted camera provided a view of the work area.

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

The ESP32 handled motion commands while the Raspberry Pi handled video. This let the team use a separate camera interface and keep video processing off the motor controller. Both input modes used the same LabVIEW connection to the ESP32.

## Operator controls

A toggle on the LabVIEW front panel selected the input mode. The two knobs accepted whole-degree settings from 0° to 180°.

| Target | Direct setting | Increase angle | Decrease angle |
| --- | --- | --- | --- |
| Servo 1 | Knob 1 | R1 | L1 |
| Servo 2 | Knob 2 | D-pad up | D-pad down |

For example, pressing R1 increased the first target angle while leaving the second unchanged. LabVIEW sent both targets together on the next update.

## Command sequence

1. LabVIEW opened a TCP connection before entering the control loop.
2. Each iteration read the selected inputs and formatted both target angles as text.
3. The ESP32 parsed the two integers and updated the servo positions.
4. The software stop button ended the loop and closed the connection.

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

The prototype demonstrated two ways to control the same mechanism with camera feedback. The team identified latency and integration across LabVIEW, the ESP32 and the Raspberry Pi as the main challenges. The report gives no measured end-to-end delay or positioning error.

The software stop closed the control connection. Motor behaviour after a lost connection and independent emergency stopping were not verified in the report. The scope was a scale model.

## Project record

Atharva Barve, Rishikesh Asgekar, Om Agrawal and Ketki Deshmukh, *Remotely Operated Heavy Machinery*, 2025 project manuscript. Section III documents the control loop and Figures 1–4 show the system architecture, interface, LabVIEW logic and camera stream. The team’s symposium poster also describes the physical prototype.

The prototype photograph comes from the team’s symposium poster. The front panel, control diagrams and camera view are Figures 2, 3a, 3b and 4 of the manuscript.

This page documents the design. The original ESP32 firmware and editable LabVIEW VI are unavailable in this repository.
