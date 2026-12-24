[All embedded projects](../../README.md)

# IoT soil monitoring system

A portable NodeMCU ESP8266 unit collects soil temperature, moisture and nutrient readings. A u-blox NEO-6M GPS receiver provides coordinates so that readings can be associated with a sampling location.

| Sensor assembly | Sliding cover |
| :---: | :---: |
| <img src="images/assembly.jpg" width="305" alt="Sensor probes extending beyond the aluminium frame with the controller mounted at the opposite end"> | <img src="images/lid.jpg" width="305" alt="Aluminium lid covering the electronics"> |

## Sensor interfaces

The three soil probes use different signal types. The moisture probe connects to the analogue input, the temperature probe uses a single digital data line, and the nutrient probe communicates through an RS-485 transceiver.

| Input | Measurement | Interface |
| --- | --- | --- |
| Capacitive probe | Soil moisture | Analogue voltage |
| DS18B20 | Soil temperature | 1-Wire |
| NPK probe | Nitrogen, phosphorus and potassium | RS-485 via a TTL converter |
| u-blox NEO-6M | Geographic coordinates | Serial TX and RX |

## Signal flow

```mermaid
flowchart TD
    N[NPK probe] <-->|RS-485| R[RS-485 to TTL converter]
    R <-->|Serial data and direction control| E[NodeMCU ESP8266]
    M[Moisture probe] -->|Analogue| E
    T[DS18B20] <-->|1-Wire| E
    G[GPS receiver] -->|Position data| E
```

The NPK probe connects to the converter through the A and B terminals. The ESP8266 uses separate lines for transmit data, receive data and direction control. A rechargeable 12 V lithium-ion battery supplies the NPK probe.

## NodeMCU pin assignments

| Peripheral | Peripheral signal | NodeMCU pin | ESP8266 GPIO |
| --- | --- | --- | --- |
| Moisture probe | Analogue output | A0 | ADC |
| DS18B20 | Data | D4 | 2 |
| RS-485 converter | RO · receiver output | D5 | 14 |
| RS-485 converter | RE · receiver enable | D2 | 4 |
| RS-485 converter | DE · driver enable | D3 | 0 |
| RS-485 converter | DI · driver input | D6 | 12 |
| GPS receiver | RX | D7 | 13 |
| GPS receiver | TX | D8 | 15 |

<details>
<summary>View the original prototype schematic</summary>

![NodeMCU connections to the three soil probes, RS-485 converter, GPS module and battery](images/schematic.png)

The pin table follows the hardware connection list. The drawing records the prototype layout. It does not specify a complete power supply design.

</details>

## Mechanical design

| First prototype · Plywood | Second prototype · Aluminium |
| :---: | :---: |
| <img src="images/plywood.jpg" width="300" alt="Controller and sensors mounted on a plywood base"> | <img src="images/aluminium.jpg" width="300" alt="Open aluminium enclosure showing the sensor wiring"> |
| The open base provides access to the wiring and sensor mounts. | The aluminium enclosure adds a sliding lid over the electronics. |

## Proposed PCB

The Altium CircuitMaker concept places the electronics on a single board to reduce the enclosure size and simplify handling. The photographs above show the wired prototypes.

<img src="images/pcb-concept.jpg" width="290" alt="Preliminary elongated PCB layout in Altium CircuitMaker">

## Measurement limits

The available documentation contains no calibration curves, reference measurements or field accuracy results. The analogue moisture signal therefore has no documented conversion to a moisture percentage. The NPK readings also lack a comparison with laboratory measurements.
