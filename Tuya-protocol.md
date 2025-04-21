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

### Command Types Identified
- Command 0x00, version 3: Status query response
- Command 0x01, version 3: Product information (sends JSON with product ID and version)
- Command 0x02, version 3: Heartbeat message
- Command 0x03, version 3: Used after receiving certain responses (possibly acknowledgment)
- Command 0x07, version 3: Report device properties (with various data types)
- Command 0x0B, version 3: Used in data transfer acknowledgment
- Command 0x0E, version 3: Connect to WiFi network (used in test mode)
- Command 0x34, version 3: Weather data request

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
The device uses a sophisticated property reporting system with various data types:
- `wifi_report_property_int8`: Reports 8-bit integer values (type=1, length=1)
- `wifi_report_property_int32`: Reports 32-bit integer values (type=2, length=4)
- `wifi_report_property_enum`: Reports enumeration values
- `wifi_report_property_string`: Reports string values
- `wifi_report_property_value`: Reports values with adaptive size (8-bit, 16-bit, or 32-bit)

### Tuya Data Points (dp) IDs used by the mower

This is the list of DPs known by the firmware. The description is filled from external sources such as
https://community.home-assistant.io/t/local-tuya-setup-for-mower/533487, and may or may not be confirmed.
| DP ID (Hex) | DP ID (Dec) | Data Type              | Size                  | Description                         | Values/Notes                | Confirmed?                                                                                                                         |
|-------------|-------------|------------------------|-----------------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0x06        | 6           | VALUE   | 16-bit value          | Unknown                             | Possibly minor sensor or reserved for future use                                                                                                 |
| 0x65        | 101         | ENUM    | Enumeration value     | Operation Mode                      | 0: Standby, 1: Charging, 2: Mowing, 3: Paused, 4: Error                                                                                       |
| 0x66        | 102         | BITMAP  | Variable-sized value  | Schedule/Program Bitmap             | Encoded weekly schedule, e.g., "1111110" for Monday–Saturday                                                                               |
| 0x67        | 103         | ENUM    | Enumeration value     | Error State (MOWER_LEAN)            | 0: No error, 1: Tilted/obstacle detected                                                                                                       |
| 0x68        | 104         | BOOLEAN | 8-bit integer value   | Cover Open                          | 0: Closed, 1: Open                                                                                                                            |
| 0x69        | 105         | VALUE   | 32-bit integer value  | Battery Level                       | Percentage, 0–100                                                                                                                             |
| 0x6A        | 106         | VALUE   | 32-bit integer value  | Work Time                           | Runtime in minutes                                                                                                                            |
| 0x6B        | 107         | BOOLEAN | 1 byte                | Edge Detection                      | 0: Disabled, 1: Enabled (speculative)                                                                                                                |
| 0x6C        | 108         | BOOLEAN | 1 byte                | Rain Sensor                         | 0: No rain, 1: Rain detected (speculative)                                                                                                           |
| 0x6D        | 109         | BOOLEAN | 1 byte                | Docking Status                      | 0: Undocked, 1: Docked (speculative)                                                                                                                 |
| 0x6E        | 110         | RAW     | String value (70B)    | GPS Coordinates                     | Latitude/longitude, encoded string (speculative)                                                                                                     |
| 0x6F        | 111         | RAW     | String value (50B)    | Schedule Data                       | Custom schedule format, e.g., start/end times (speculative)                                                                                          |
| 0x70        | 112         | RAW     | String value (90B)    | Map Data                            | Robot vacuum-style map, hex-encoded (speculative)                                                                                                   |
| 0x71        | 113         | RAW     | String value (25B)    | Error Log                           | Encoded fault history (speculative)                                                                                                                  |
| 0x72        | 114         | BOOLEAN | 1 byte                | Auto Mode                           | 0: Manual, 1: Automatic                                                                                                                       |
| 0x73        | 115         | ENUM    | 1 byte                | Zone Selection                      | 0: Zone 1, 1: Zone 2, etc. (speculative)                                                                                                             |
| 0x74        | 116         | BOOLEAN | 8-bit integer value   | Child Lock                          | 0: Disabled, 1: Enabled (speculative)                                                                                                                |
| 0x75        | 117         | BOOLEAN | 1 byte                | OTA Update Flag                     | 0: Idle, 1: Update pending (speculative)                                                                                                             |
| 0x76        | 118         | BOOLEAN | 8-bit integer value   | Boundary Wire Signal                | 0: No signal, 1: Signal detected (speculative)                                                                                                       |
| 0x79        | 121         | VALUE   | 32-bit value          | Cutting Height                      | Height in mm, e.g., 30 = 30mm (speculative)                                                                                                          |
| 0x7A        | 122         | VALUE   | 32-bit value          | Motor Current                       | mA value, e.g., 500 = 500mA (speculative)                                                                                                            |
| 0x7B        | 123         | VALUE   | 32-bit value          | Voltage                             | Battery voltage, e.g., 2400 = 24.0V (speculative)                                                                                                    |
| 0x7C        | 124         | ENUM    | 1 byte                | Mowing Pattern                      | 0: Spiral, 1: Random, 2: Grid (speculative)                                                                                                          |
| 0x7D        | 125         | ENUM    | 1 byte                | Blade Status                        | 0: OK, 1: Worn, 2: Broken (speculative)                                                                                                              |
| 0x7E        | 126         | ENUM    | 1 byte                | Rain Delay                          | 0: Off, 1: 1h, 2: 2h, ..., 24: 24h (speculative)                                                                                                     |
| 0x83        | 131         | BITMAP  | Variable              | Fault Bitmap                        | Bitmask for errors, e.g., 0x01: Motor fault (speculative)                                                                                            |
| 0x86        | 134         | STRING  | Variable              | Wi-Fi SSID                          | Connected network name (speculative)                                                                                                                 |
| 0x87        | 135         | STRING  | Variable              | Wi-Fi Password                      | Network password (rarely exposed, speculative)                                                                                                       |
| 0x88        | 136         | STRING  | Variable              | Device Name                         | Custom name set in app (speculative)                                                                                                                 |
| 0x8B        | 139         | RAW     | String value (2B)     | Button Press                        | 0x0001: Start, 0x0002: Stop (speculative)                                                                                                            |
| 0x8C        | 140         | RAW     | Variable              | Diagnostic Data                     | Manufacturer-specific debug info (speculative)                                                                                                       |
| 0x8D        | 141         | RAW     | Variable              | Reserved                            | Unused or custom feature (speculative)                                                                                                               |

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

## Next Steps for Further Analysis
1. Determine the mapping between property IDs and robomower functionality
2. Explore the specific control commands used to operate the robomower
3. Investigate the security mechanisms used in the connection process
4. Look for any debug or diagnostic modes in the firmware
5. Determine if the module uses Tuya's cloud infrastructure or a custom solution
