### FlatSat Elements
FlatSat testbed consists of 6 main components: 
- **On-Board Computer (OBC)**
   - OBC 0
   - OBC 1
- **Tracking, Telemetry & Command subsystem (TTC)**
   - TTC 0
   - TTC 1
- **Maximum Power Point Tracker (MPPT)**
- **Power Conditioning and Distribution Unit (PCDU)**
- **Battery pack (BAT)**
- **Attitude Determination and Control subsystem (ADCS)**
   - ADCS computer (ADCS OBC R3)
   - ADCS torquer rod controller and gyro interface (ADCS TR3)
   - Reaction wheel (ADCS REWL)

FlatSat can communicate with the adjacent ground station (GND) comprising of two antennas. 

### FlatSat Communication
The communication between units is done via mutual **CAN (Controller Area Network) bus**, which allows all units to be interconnected. CAN bus is a standard, a message-based multi-master protocol, allowing for simultaneously broadcasting a single message on every node on the network. This means there is no need for a single master - instead, all devices operate on the same level. 

On FlatSat, **CSP CAN** protocol is utilized. The header of the CSP protocol consists of 4 bytes, allowing 2 bits for priority, 5 bits for destination address and 6 bits for destination port address. CSP protocol further simplifies user interaction with FlatSat as every unit owns an ID number which can be used to be communicated with. Find more information in the [libcsp repository](https://github.com/libcsp/libcsp).

The list of all FlatSat units and their CAN CSP ID numbers are listed below. This is the number that needs to be used when interfacing with any of the units on FlatSat.
| Unit | Description | CSP ID |
| --- | --- | --- |
| Reserved | Reserved for PC terminal | 0 |
| MPPT | Maximum Power Point Tracker | 1 |
| BAT | Battery pack | 2 |
| PCDU | Power Conditioning & Distribution Unit | 3 |
| TTC0 | VHF/UHF Transceiver (primary) | 4 |
| TTC1 | VHF/UHF Transceiver (secondary) | 5 |
| ADCS OBC | ADCS Computer | 6 |
| ADCS TR3 | Torquer Rod Controller and Gyro Interface | 7 |
| ADCS REWL | Reaction Wheel | 8 |
| GPS | GPS Receiver | 10 |
| OBC0 | On-Board Computer (primary) | 12 |
| OBC1 | On-Board Computer (secondary) | 13 |
| GND TTC1 | Ground Station radio channel 1 | 16 |
| GND TTC2 | Ground Station radio channel 2 | 17 |
| GND | Ground Station | 20 |

# GET parameters
All FlatSat units continuously monitor some of their parameters and make them available (global) on the CAN network. If one wishes to, for example, obtain certain parameter on a PC or a different unit, this is possible with the following procedure.

