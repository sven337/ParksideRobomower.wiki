# Parkside Robomower - Tuya WBR3 WiFi Chip Analysis

LLM-generated notes from my RE. Some is hallucinated, but a lot remains relevant.

## Overview
The Parkside Robomower uses a Tuya WBR3 WiFi chip for connectivity, the MCU communicates with it over the "well known" Tuya serial protocol.

## Tuya Serial Protocol Command Table

Protocol is documented by Tuya.

The following table summarizes the main Tuya serial protocol commands, their command codes, direction, and meaning, based on the official Tuya Serial Communication Protocol documentation 
https://developer.tuya.com/en/docs/iot/tuya-cloud-universal-serial-port-access-protocol

| Command Code | Direction         | Name/Action                          | Description                                                                                         |
|--------------|-------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------|
| 0x00         | Module ↔ MCU      | Heartbeat                            | Keepalive message; module sends every second until response, then every 15s.                        |
| 0x01         | Module → MCU      | Query Product Info                   | Requests product ID and MCU firmware version.                                                       |
| 0x01         | MCU → Module      | Product Info Response                | Responds with PID, version, and config info.                                                        |
| 0x02         | Module → MCU      | Query Working Mode                   | Requests info on network mode indication and reset.                                                 |
| 0x02         | MCU → Module      | Working Mode Response                | Responds with GPIO config for LED/reset or indicates MCU handles events.                            |
| 0x03         | Module → MCU      | Report Network Status                | Notifies MCU of Wi-Fi/Bluetooth status (pairing, connected, etc.).                                  |
| 0x03         | MCU → Module      | Network Status Ack                   | Acknowledges network status report.                                                                 |
| 0x04         | MCU → Module      | Reset Wi-Fi                          | Requests module to reset and enter pairing mode.                                                    |
| 0x04         | Module → MCU      | Reset Wi-Fi Ack                      | Acknowledges reset.                                                                                 |
| 0x05         | MCU → Module      | Reset Wi-Fi + Select Pairing Mode    | Resets and selects pairing mode (EZ/AP).                                                            |
| 0x05         | Module → MCU      | Reset + Pairing Mode Ack             | Acknowledges reset + pairing mode.                                                                  |
| 0x06         | Module → MCU      | Send Commands                        | Module sends DP (data point) commands to MCU (e.g., turn on/off, set value).                        |
| 0x07         | MCU → Module      | Report Status (Async)                | MCU reports DP status changes to module.                                                            |
| 0x08         | Module → MCU      | Query DP Status                      | Module requests all DP statuses from MCU.                                                           |
| 0x0A         | Module → MCU      | Start OTA Update                     | Notifies MCU of incoming firmware update and size.                                                  |
| 0x0A         | MCU → Module      | OTA Update Ack                       | MCU acknowledges and specifies packet size.                                                         |
| 0x0B         | Module → MCU      | OTA Data Packet                      | Module sends firmware update data.                                                                  |
| 0x0B         | MCU → Module      | OTA Data Ack                         | MCU acknowledges receipt of OTA data packet.                                                        |
| 0x0C         | MCU → Module      | Get System Time (GMT)                | MCU requests GMT time from module.                                                                  |
| 0x0C         | Module → MCU      | System Time Response                 | Module responds with current GMT time.                                                              |
| 0x1C         | MCU → Module      | Get Local Time                       | MCU requests local time (with timezone/DST).                                                        |
| 0x1C         | Module → MCU      | Local Time Response                  | Module responds with current local time.                                                            |
| 0x20         | MCU → Module      | Enable Weather Services              | MCU requests weather data (e.g., temp, pm25).                                                       |
| 0x20         | Module → MCU      | Weather Service Ack                  | Module acknowledges weather service enable.                                                         |
| 0x21         | Module → MCU      | Weather Data                         | Module sends weather data to MCU.                                                                   |
| 0x22         | MCU → Module      | Report Status (Sync)                 | MCU reports DP status and waits for confirmation.                                                   |
| 0x23         | Module → MCU      | Report Status Result                 | Module responds to sync status report (success/fail).                                               |
| 0x24         | MCU → Module      | Get Wi-Fi Signal Strength            | MCU requests RSSI from module.                                                                      |
| 0x24         | Module → MCU      | Wi-Fi Signal Strength Response       | Module responds with RSSI (dBm).                                                                    |
| 0x25         | MCU → Module      | Disable Heartbeats                   | MCU disables heartbeat messages (for power saving).                                                 |
| 0x25         | Module → MCU      | Disable Heartbeat Ack                | Module acknowledges disabling heartbeat.                                                            |
| 0x28         | MCU → Module      | Map Streaming (Robot Vacuum)         | MCU streams map data for robot vacuum.                                                              |
| 0x2A         | MCU → Module      | Serial Port Pairing                  | MCU sends pairing info (SSID/pass) for local pairing.                                               |
| 0x2B         | MCU → Module      | Get Network Status                   | MCU requests current network status.                                                                |
| 0x2B         | Module → MCU      | Network Status Response              | Module responds with current network status.                                                        |
| 0x2C         | MCU → Module      | Test Wi-Fi Connection                | MCU sends SSID/password to test Wi-Fi connection.                                                   |
| 0x2C         | Module → MCU      | Wi-Fi Connection Test Result         | Module responds with test result.                                                                   |
| 0x2D         | MCU → Module      | Get MAC Address                      | MCU requests module MAC address.                                                                    |
| 0x2D         | Module → MCU      | MAC Address Response                 | Module responds with MAC address.                                                                   |
| 0x33         | Module ↔ MCU      | RF Functionality                     | RF learning, sending, and reporting (subcommands).                                                  |
| 0x34         | Module ↔ MCU      | Extended Services                    | Time service, reset status, info queries, map session ID, etc. (subcommands).                       |
| 0x35         | Module ↔ MCU      | Bluetooth Features                   | Bluetooth test, connection status, remote control, etc. (subcommands).                              |
| 0x36         | Module ↔ MCU      | Extended DP Service                  | Enable/report/send extended data points (voice modules, etc.).                                      |
| 0x37         | Module ↔ MCU      | File Transfer Service                | File download/upload, info sync, transfer, execution results (subcommands).                         |
| 0x60–0x65    | Module ↔ MCU      | Voice Features                       | Voice status, mute, volume, audio test, alarms, media, etc. (subcommands).                          |

**Notes:**
- "Module ↔ MCU" means the command can be sent in both directions, often with different subcommands or data.
- Many commands (especially 0x34, 0x35, 0x36, 0x37, 0x65) use subcommands in the data field to specify the exact operation.
- All frames begin with header `0x55aa`, have a version byte, command byte, 2-byte data length, data, and a checksum.

### **Data Unit Types**
| Type | Data Type | Length | Description                        |
|------|-----------|--------|------------------------------------|
| 0x00 | Raw       | N      | Raw data, passed to cloud          |
| 0x01 | Boolean   | 1      | 0x00 or 0x01                       |
| 0x02 | Value     | 4      | Integer, big-endian                |
| 0x03 | String    | N      | ASCII string                       |
| 0x04 | Enum      | 1      | Enum value (0–255)                 |
| 0x05 | Bitmap    | 1/2/4  | Fault bitmap, big-endian           |

## Tuya Serial Protocol Subcommands Table

---

### **Command 0x33: RF Functionality**

| Subcommand | Meaning                                 | Notes/Values                        |
|------------|-----------------------------------------|-------------------------------------|
| 0x01       | RF learning control                     | 0x01: enter learning; 0x02: exit    |
| 0x02       | Send RF data                            | See protocol for structure          |
| 0x03       | Report RF learning result               | 0x00: fail, 0x01: success           |

---

### **Command 0x34: Extended Services**

| Subcommand | Meaning                                 | Notes/Values                        |
|------------|-----------------------------------------|-------------------------------------|
| 0x01       | Enable time service notification        | 0x00: fail, 0x01: success           |
| 0x02       | Time service notification (send time)   | 7 bytes: time data                  |
| 0x03       | Proactively request weather data        | No extra data                       |
| 0x04       | Enable reset status notification        | 0x00: fail, 0x01: success           |
| 0x05       | Reset status notification               | 0x00: hardware, 0x01: app, 0x02: factory reset |
| 0x06       | Get map session ID (robot vacuum)       | 0x00: success, 0x01: not enabled, 0x02: fail |
| 0x07       | Get info about Wi-Fi module             | Data code: 0xff (all), 0x01 (SSID), 0x02 (country), 0x03 (SN), etc. |
| 0x0B       | Report status (record-type)             | See protocol for details            |

---

### **Command 0x35: Bluetooth Features**

| Subcommand | Meaning                                 | Notes/Values                        |
|------------|-----------------------------------------|-------------------------------------|
| 0x01       | Bluetooth functional test               | 0x00: fail, 0x01: success           |
| 0x04       | Report Bluetooth connection status      | Status: 0x00–0x04 (see protocol)    |
| 0x05       | Request Bluetooth connection status     | Status: 0x00–0x04                   |
| 0x06       | Data notification for BLE/Beacon remote | See protocol for structure          |

---

### **Command 0x36: Extended DP Service**

| Subcommand | Meaning                                 | Notes/Values                        |
|------------|-----------------------------------------|-------------------------------------|
| 0x01       | Enable extended DP service              | 0x00: fail, 0x01: success           |
| 0x02       | Send commands of extended DPs           | Data units follow                    |

---

### **Command 0x37: File Transfer Service**

| Subcommand | Meaning                                 | Notes/Values                        |
|------------|-----------------------------------------|-------------------------------------|
| 0x01       | File download notification              | 0x01: fixed value                   |
| 0x02       | File information sync                   | See protocol for structure          |
| 0x03       | File transfer (download/upload)         | See protocol for structure          |
| 0x04       | Update file transfer status             | 0x00: success, 0x01: fail           |
| 0x05       | Execution result                        | 0x00: success, 0x01: progress, 0x02: error |
| 0x06       | Initiate file upload                    | 0x00: fail, 0x01: success           |
| 0x07       | File upload                             | See protocol for structure          |
| 0x08       | File transfer result                    | 0x00: success, 0x01: fail           |

---

### **Command 0x60–0x65: Voice Features**  
*(VWXR2 voice module, see protocol for full details)*

| Command | Subcommand | Meaning                                 | Notes/Values                        |
|---------|------------|-----------------------------------------|-------------------------------------|
| 0x65    | 0x00       | Play/pause, BT play, group control      | JSON payload                        |
| 0x65    | 0x01       | Status notification                     | JSON payload                        |
| 0x65    | 0x02       | Wake up module                          | No extra data                       |
| 0x65    | 0x03       | Turn on/off ASR                         | 0x00: off, 0x01: on                 |
| 0x65    | 0x04       | ASR processing notification             | JSON payload                        |
| 0x65    | 0x05       | Query current playing media             | JSON payload                        |
| 0x65    | 0x06       | Report status to module                 | 0x00: fail, 0x01: success           |
| 0x65    | 0x07       | Report recording (auto)                 | 0x00: stop, 0x01: start             |
| 0x65    | 0x08       | Report recording (manual)               | 0x00: stop, 0x01: start             |
| 0x65    | 0x09       | Turn on/off alarms                      | 0x00: off, 0x01: on                 |
| 0x65    | 0x0A       | Send alarms                             | See protocol for structure          |
| 0x65    | 0x0B       | Query alarm list                        | No extra data                       |
| 0x65    | 0x0C       | Turn on/off local alarms                | 0x00: off, 0x01: on                 |
| 0x65    | 0x0D       | Manage alarms (JSON)                    | JSON payload                        |
| 0x65    | 0x0E       | Query number of reminders               | No extra data                       |
| 0x65    | 0x0F       | Send alarm data (JSON)                  | JSON payload                        |

---

### **Other Notable Subcommands**

- **0x28/0x30** (Map streaming for robot vacuum):  
  - No explicit subcommands, but data fields include map ID, session, and offsets.

### Initialization Sequence
1. The system initializes WiFi buffers with `wifi_init_connection()`, which primarily calls `initialize_wifi_buffers()`
2. A factory test attempts to connect to a specific test network (likely "tuya_mdev_test") by sending command 0x0E with version 3
3. The device waits for connection status, periodically retrying up to 2000 iterations

### Command Structure
- Commands to the WiFi module follow a specific format:
  - Starts with 'U' (0x55) followed by 0xAA (appears as -0x56 in signed representation)
  - Version field in byte 3 (passed as `param_1` in `wifi_send_command`), typically 0x03 for MCU->module communication
  - Command type in byte 4 (passed as `param_2` in `wifi_send_command`)
  - Length bytes in positions 5-6 (MSB first)
  - Payload data (if any)
  - Checksum byte (calculated by summing all previous bytes)

### Product Information Format
The product info command sends a JSON string with:
```json
{
  "p": "icw5sal7xfcevsve",  // Product ID
  "v": "0.4.8",            // Firmware version
  "m": 1                   // Mode (possibly)
}
```

### Property Reporting System
- `wifi_report_property_int8`: Reports 8-bit integer values (type=1, length=1)
- `wifi_report_property_int32`: Reports 32-bit integer values (type=2, length=4)
- `wifi_report_property_enum`: Reports enumeration values
- `wifi_report_property_string`: Reports string values
- `wifi_report_property_value`: Reports values with adaptive size (8-bit, 16-bit, or 32-bit)

## Tuya Data Points (dp) IDs used by the mower
# Parkside Robotic Lawnmower Tuya Datapoints

Obtained from https://eu.platform.tuya.com/cloud/explorer?interfaceId=1633384843284840468

| ID | Name | Code | Access | Description | Type | Range/Values |
|----|------|------|--------|-------------|------|--------------|
| 6 | Remaining Battery | battery_percentage | rw | Battery level only needs to be reported, not sent down | value | 0-100% |
| 101 | Machine Status | MachineStatus | ro | Standby, charging, mowing, paused, returning to station, updating, fixed point mowing, error, self-test, charging with task, emergency stop (please release emergency stop on machine), locked. Note: Only in standby and charging states can the APP modify appointment, partition, and setting parameters. Other states do not allow parameter modification. | enum | STANDBY, CHARGING, MOWING, PAUSED, PARK, UPDATA, FIXED_MOWING, ERROR, SELF_TEST, CHARGING_WITH_TASK_SUSPEND, EMERGENCY, LOCKED |
| 102 | Machine Error | MachineError | ro | Tilt less than 24, tilt greater than 35, no boundary signal, left motor stall, right motor stall, battery voltage high, battery temperature abnormal, discharge error, charging overheating, battery damage, battery voltage low, discharge overcurrent, discharge overheating, charging voltage low, battery abnormal needs restart, IMU failure, boundary sensor failure, rain sensor failure, Hall sensor failure, machine tilting, machine outside boundary, machine lifted, machine trapped, mowing motor fault, machine overturn, motor overcurrent, motor Hall error, motor board communication abnormal, boundary detection communication abnormal, motor error | bitmap | FAULT_LEAN, FAULT_TOO_STEEP, NO_SIGNAL, L_MOTOR_ERROR, R_MOTOR_ERROR, BATTERY_VOL_HIG, B_TEMP_ERROR, DISCHAR_ERROR, CHARGE_OVERTEMP, BATTERY_DAMAGE, BATTERY_LOWDIS, CHARGE_CURDIS, CHARGE_TEMP, UNEXCEPECT_LOW, B_ERROR_RESET, IMU_INVALID, EMS_INVALID, RAIN_INVALID, HALL_INVALID, STEEP_OVER_3S, OUTSIDE_AREA, LIFTED, TRAPPED, B_MOTOR_ERROR, OVERTURN, MOTOR_OVERCUR, MOTOR_HALL, MOTOR_DISCON, EMS_DISCONNECT, MOTOR_ERROR |
| 103 | Machine Warning | MachineWarning | ro | Machine tilting, please check working area; Machine tilt angle too large, please check; Returning to station to avoid rain; Battery low, will start charging soon; No signal, please check boundary wire; Please close cover, waiting for machine to work; Machine at station, please move machine out; Machine not at station, please move to station; Please move machine inside boundary and try again; Fixed point mowing work finished; Charging unstable, please check charging contacts; Charging interrupted, please check station power; Work interrupted, please restart work; Current work stopped, please check surrounding environment; Please open physical switch and try again; Please press start button; Appointment time greater than 30 minutes; Appointment time invalid; Charging current low; Avoiding rain; Update failed; Continue work prompt; Machine emergency stop; Screen locked; Discharge abnormal; Battery temperature abnormal | enum | MOWER_LEAN, MOWER_STEEP, RAIN_PARK, BATTERY_NOT_ENOUGH, NO_LOOP_SIGNAL, CLOSE_TOPCOVER, MOWER_IN_STATION, MOWER_OUT_STATION, PLACE_INSIDE_STATION, FIXED_END, CHARGING_DISCONNECT, CHARGING_PAUSE, WORK_INTERRUPT, FIXED_MOWING_INTERUPT, TURN_ON_BUTTON, PRESS_START_KEY, TIMESET_30MIN, TIMESET_UNLEGAL, CHARGR_CURRENT_LOW, RAIN_OUT_STATION, UPDATA_FAIL, CONTINUE_TOOLTIP, MOWER_EMERGENCY, MOWER_UI_LOCKED, DISCHARGE_ERROR, CHARGE_TEMP_ERROR |
| 104 | Rain Mode Switch | MachineRainMode | rw | 0 is off, 1 is on | bool | true/false |
| 105 | Working Time | MachineWorktime | rw | | value | 1-99 hours |
| 106 | Machine Password | MachinePassword | ro | | value | 1111-4444 |
| 107 | Clear Appointments | ClearAppointment | wr | | bool | true/false |
| 108 | Query Appointment | QueryAppointment | wr | | bool | true/false |
| 109 | Query Partition | QueryPartition | wr | | bool | true/false |
| 110 | Machine Appointment | MachineAppointment | rw | Data format: Day of week(0-6)(u8) + Start hour(00-23)(u8) + Start minute(00-59)(u8) + End hour(00-23)(u8) + End minute(00-59)(u8). 7 groups of data, each in format above, total 35 bytes. Appointments start from Sunday: Sunday, Monday...Saturday | raw | max 128 bytes |
| 111 | Error Log | MachineErrorLog | ro | Machine error log, 10 entries, each 5 bytes, total 50 bytes. Start time: 1970.1.1 00:00:00. Data format: Error time(uint32_t)(seconds) + Error number(uint8_t)(see error list) | raw | max 128 bytes |
| 112 | Work Log | MachineWorkLog | ro | Machine work log, 10 entries, each 9 bytes, total 90 bytes (read-only). Start time: 1970.1.1 00:00:00. Work start time(uint32_t)(seconds) + Work duration(uint32_t)(seconds) + Work status(uint8_t 0x01 auto mowing, 0x02 fixed point mowing) | raw | max 128 bytes |
| 113 | Machine Partition | MachinePartition | rw | Partition parameters: each entry 5 bytes, total 25 bytes (sum of 5 partition area percentages ≤ 100). Partition entrance length(0-500m)(uint32) + Partition area percentage(0-100)(uint8). Note: Customer set partition entrance length must be > 0, sum of five partition area percentages ≤ 100% | raw | max 128 bytes |
| 114 | Reserved Boolean 1 | boolreserved01 | rw | | bool | true/false |
| 115 | Machine Control Command | MachineControlCmd | wr | 1. Pause work, 2. Cancel work, 3. Continue work, 4. Start mowing, 5. Start fixed point mowing, 6. Start return to station. Control details: 1. In standby: can send mowing, return, fixed mowing commands; 2. In charging: can only send mowing command, not return or fixed mowing; 3. In mowing: can send pause; 4. In pause: can send cancel work and continue work; 5. In return, fixed mowing: cannot pause, can only send cancel work; 6. In other states: cannot send any control commands | enum | PauseWork, CancelWork, ContinueWork, StartMowing, StartFixedMowing, StartReturnStation |
| 116 | Machine Cover | MachineCover | ro | Machine protective cover function, 0 is closed, 1 is open | bool | true/false |
| 117 | Reserved Boolean 2 | boolreserved02 | rw | For modifying PIN code function, reporting status, used with 106 | bool | true/false |
| 118 | Reserved Boolean 3 | boolreserved03 | rw | Hedgehog protection function, 0 is off, 1 is on | bool | true/false |
| 121 | Reserved Value 1 | valuereserved01 | rw | Feature name: Backward Blade Stop. Data transmission type: can send and report. Data type: value. Feature property: value range 0-1. Note: 0 is off, 1 is on | value | 0-9999 |
| 122 | Reserved Value 2 | valuereserved02 | rw | | value | 0-9999 |
| 123 | Reserved Value 3 | valuereserved03 | rw | | value | 0-9999 |
| 124 | Reserved Enum 1 | enumreserved01 | rw | | enum | 1, 2, 3, 4, 5 |
| 125 | Reserved Enum 2 | enumreserved02 | rw | | enum | 1 |
| 126 | Reserved Enum 3 | enumreserved03 | rw | | enum | 1 |
| 131 | Reserved Fault 1 | faultreserved01 | ro | | bitmap | 1 |
| 134 | Reserved String 1 | strreserved01 | rw | | string | max 255 chars |
| 135 | Reserved String 2 | strreserved02 | rw | | string | max 255 chars |
| 136 | Reserved String 3 | strreserved03 | rw | | string | max 255 chars |
| 139 | Reserved Raw 1 | rawreserved01 | rw | The first byte represents rain compensation switch, the second byte represents rain compensation duration | raw | max 128 bytes |
| 140 | Reserved Raw 2 | rawreserved02 | rw | | raw | max 128 bytes |
| 141 | Reserved Raw 3 | rawreserved03 | rw | | raw | max 128 bytes | 

### Packet Processing
1. Data is received byte-by-byte via UART and stored in a buffer
2. `wifi_process_received_byte` adds each byte to a circular buffer
3. `wifi_parse_received_packets` scans for valid packet headers ('U' followed by 0xAA) and command type 0x00
4. When a valid packet is found:
   - Length is extracted from bytes 5-6, with MSB in byte 5 and LSB in byte 6
   - Checksum is verified using `wifi_calculate_checksum`
   - Packet is processed by `wifi_handle_received_packet`

### Command Handler Functions
The `wifi_handle_received_packet` function processes different command types:
- Case 0: `wifi_handle_status_query` - Responds to status queries
- Case 1: `wifi_send_product_info` - Sends product information JSON
- Case 2: `wifi_send_heartbeat` - Sends a heartbeat message
- Case 3: Sets status variable based on received state and may trigger weather data requests
- Case 4-5: Set flag variables to 1 (possibly status indicators)
- Case 6: `wifi_handle_property_packet` - Processes property data packets
- Case 8: `wifi_send_device_information` - Reports detailed device information
- Case 10 (0x0A): Handle received data with length verification
- Case 11 (0x0B): Handle data transfer responses
- Case 14 (0x0E): `wifi_set_connection_result` - Sets WiFi connection status
- Case 28 (0x1C): `wifi_process_update_command` - Handles firmware update commands
- Case 36 (0x24): `wifi_handle_reset_command` - Processes reset commands
- Case 52 (0x34): `wifi_handle_control_command` - Processes control commands with different types:
  - Type 1: Unknown
  - Type 2: Network-related commands (9 bytes)
  - Type 3: Unknown
  - Type 4: Unknown
  - Type 5: Control actions with additional command-specific values (0, 1, 2)

### Data Flow
1. Commands are sent via UART3 to the WiFi module using `wifi_send_command()`
2. Data is transmitted through `wifi_send_data()` which ultimately calls `wifi_uart_send()`
3. The UART transmission is handled through lower-level UART functions
4. Responses are read from UART buffer and processed by `wifi_process_received_data()`
5. Connection status is polled via `wifi_get_connection_status()`, which returns the current state after processing received data

### Connection Status
- 0: Not connected/initializing
- 1: Successfully connected
- -1 (0xFF): Connection failed

### Test Mode
- During factory testing, the device attempts to connect to a specific network:
  - Likely SSID: "tuya_mdev_test"
  - Connection attempts timeout after 2000 iterations
  - Successful connection results in "PASS" status (0x01)
  - Failed connection results in "NG" (No Good) status

### UART Communication
- UART3 is used for communication with the WiFi module
- A FIFO buffer is used to handle incoming data from the module
- Data received from the WiFi module is processed and potentially triggers status updates

## Tuya Protocol Details
The communication follows the standard Tuya IoT protocol with:
1. Data point (DP) system for representing device state and capabilities
2. JSON-based product information similar to Tuya's standard format
3. Property-based reporting system for device state
4. Command/response mechanism for actions and control
5. Firmware update capabilities via the WiFi module

