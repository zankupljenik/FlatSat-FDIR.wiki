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
All FlatSat units continuously monitor some of their parameters and make them available (global) on the CAN network. If one wishes to, for example, obtain a certain parameter on a PC or a different unit, this is possible with the following procedure.

1. Define remote global parameter
```
data_type _global_parameter;
PARAM_DEFINE_REMOTE(global_parameter, unit CSP ID, parameter ID, parameter type, size (elements), stride, telemetry parameter, &_global_parameter);
```
2.1. Store it in the local variable (Option 1)
```
data_type local_parameter;

param_pull_single(&global_variable, offset, verbose, unit CSP ID, timeout, paramver); // obtain the global parameter
param_get(&global_variable, output buffer, &local_variable); // translate it into a local variable
```
2.2. Store it in the local variable (Option 2)
```
char buffer_name[size];
param_queue_t queue_name;
param_queue_init(&queue_name, buffer_name, size, used, type, paramver);
param_queue_add(&queue_name, &global_variable_1, offset, &local_variable_1);
...
param_queue_add(&queue_name, &global_variable_n, offset, &local_variable_n);
paral_pull_queue(&queue_name, verbose, unit CSP ID, timeout);
```

`param_pull_single` is the most suitable choice when one parameter (or a small number of them) needs to be retrieved. This opens the connection, obtains the global parameter value and closes the connection. Doing so for every parameter one wishes to retrieve is very time consuming so a better option is using `param_pull_queue` instead.

# SET parameters
Similarly, local parameters can be set to a certain value and made global so the latest value is available throughout the CAN network. This is done with the following procedure.

1. Define remote global parameter
```
data_type _global_parameter;
PARAM_DEFINE_REMOTE(global_parameter, unit CSP ID, parameter ID, parameter type, size (elements), stride, telemetry parameter, &_global_parameter);
```
2. Set the local variable
```
data_type local_variable = new_value;
```
3.1. Push the value to CAN network (Option 1)
```
param_get(&global_variable, output buffer, &local_variable); // translate it into a global variable
param_push_single(&global_variable, offset, verbose, unit CSP ID, timeout, paramver); // push the local value to the global variable
```
3.2. Push the value to CAN network (Option 2)
```
char buffer_name[size];
param_queue_init(&queue_name, buffer_name, size, used, type, paramver);
param_queue_add(&queue_name, &global_variable_1, offset, &local_variable_1);
...
param_queue_add(&queue_name, &global_variable_n, offset, &local_variable_n);
param_push_queue(&queue_name, verbose, unit CSP ID, timeout);
```

`param_push_single` is the most suitable choice when one parameter (or a small number of them) needs to be updated. This opens the connection, updates the global parameter value and closes the connection. Doing so for every parameter one wishes to update is very time consuming so a better option is using `param_push_queue` instead.

# How it works (Example)
The following example shows multiple ways a certain FlatSat parameter can be retrieved, set or manipulated. Different ways, presented in this page are used.
```
/* parameters definitions */
uint8_t _fdir_obc_flag;
#define OBC_FLAG 1001
PARAM_DEFINE_STATIC_RAM(OBC_FLAG, fdir_obc_flag, PARAM_TYPE_UINT8, 1, 0, PM_CONF, NULL, "", &_fdir_obc_flag,);

uint16_t _fdir_mppt_i_out; /*153 - mppt current out*/
PARAM_DEFINE_REMOTE(fdir_mppt_i_out, 1, 153, PARAM_TYPE_UINT16, 1, 0, PM_REMOTE | PM_READONLY, &_fdir_mppt_i_out);

uint16_t _fdir_mppt_v_out; /*151 - mppt voltage out*/
PARAM_DEFINE_REMOTE(fdir_mppt_v_out, 1, 151, PARAM_TYPE_UINT16, 1, 0, PM_REMOTE | PM_READONLY, &_fdir_mppt_v_out);

int16_t _fdir_pcdu_temp; /*401 - pcdu temperature*/
PARAM_DEFINE_REMOTE(fdir_pcdu_temp, 3, 401, PARAM_TYPE_INT16, 1, 0, PM_REMOTE | PM_READONLY, &_fdir_pcdu_temp);

/* local variables definitions */
uint8_t local_obc_flag = 0;   
uint16_t local_fdir_mppt_i_out;
uint16_t local_fdir_mppt_v_out;
int16_t local_fdir_pcdu_temp;

/* Pull parameters */
char buf_mppt[34];
param_queue_t queue_mppt;
param_queue_init(&queue_mppt, buf_mppt, 34, 0, PARAM_QUEUE_TYPE_GET, 2);
param_queue_add(&queue_mppt, &fdir_mppt_i_out, 0, &local_fdir_mppt_i_out);
param_queue_add(&queue_mppt, &fdir_mppt_v_out, 0, &local_fdir_mppt_v_out);
param_pull_queue(&queue_mppt, 0, 1, 1000);

param_pull_single(&fdir_pcdu_temp, 0, 0, 3, 250, 1);

/* Get parameters */
param_get(&fdir_mppt_i_out, 0, &local_fdir_mppt_i_out);
param_get(&fdir_mppt_v_out, 0, &local_fdir_mppt_v_out);
param_get(&fdir_pcdu_temp, 0, &local_fdir_pcdu_temp);

/* Main code */
printf("mppt_i_out: %d \t \t", local_fdir_mppt_i_out);
printf("mppt_v_out: %d \t \t", local_fdir_mppt_v_out);
printf("pcdu_temp: %d \t", local_fdir_pcdu_temp);

local_obc_flag = 1; 

/* Set parameters */
param_set(&fdir_obc_flag, 0, &local_obc_flag); // set the obc flag to 1
```