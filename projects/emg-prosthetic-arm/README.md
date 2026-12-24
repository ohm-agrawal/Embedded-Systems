[All embedded projects](../../README.md)

# EMG-controlled prosthetic arm

The prototype uses electrical activity from the forearm to control servo motors in a 3D-printed prosthetic arm. The bench setup isolates the control system by connecting a single servo to an Arduino Uno. A white cross-shaped arm on the servo shaft makes rotation visible without the prosthetic linkage.

## Signal path

```mermaid
flowchart TD
    A[Forearm surface electrodes] --> B[EMG sensor]
    B -->|Sensor output| C[Arduino Uno]
    C -->|Position command| D[Servo motor]
    D --> E[Servo horn rotation]
```

Surface electrodes pick up changes in electrical activity as the forearm muscles contract and relax. The electromyography (EMG) sensor supplies a signal to the Arduino Uno, which converts the sensor reading into a servo command.

| Signal acquisition | Bench electronics |
| :---: | :---: |
| <img src="images/surface-electrodes.jpg" width="310" alt="Two wired surface electrodes on the forearm"> | <img src="images/test-bench.jpg" width="330" alt="Arduino Uno, breadboard, sensor interface, batteries and servo on the test bench"> |

## Servo response

**[Watch the hand and servo demonstration](media/servo-demo.mp4)** · 10.4 seconds · Silent MP4

The test alternates between a clenched fist and an open hand. The two frames below show the white servo horn at different orientations. The servo appears in the lower-left corner of each frame.

| Clenched fist | Open hand |
| :---: | :---: |
| ![Clenched fist with the long arm of the servo horn nearly horizontal](images/closed-hand.jpg) | ![Open hand with the long arm of the servo horn nearly vertical](images/open-hand.jpg) |

The horn also changes position while the hand remains closed. These observations show servo movement during the test, but they do not establish a repeatable angle for either hand position.

## Test scope

The bench test covers a single unloaded servo. The footage does not show the assembled arm gripping an object. Grip force, response time and positioning accuracy remain unmeasured in the available records.

The sensor model, pin assignments, signal processing settings and firmware are undocumented. The diagram describes the functional signal path only.
