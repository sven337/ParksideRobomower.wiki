# Parkside Robomower - Tuya WBR3 WiFi Chip Analysis

LLM-generated notes from my RE. Some is hallucinated, but a lot remains relevant.
## Overview
The Parkside Robomower uses a Tuya WBR3 WiFi chip for connectivity. Based on the decompiled code, the device establishes communication through a UART interface to the WiFi module.

## Communication Protocol Analysis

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

### Device Information Properties
When sending device information, the following properties are reported:
- Property 0x06: 16-bit value
- Property 0x65: Enumeration value
- Property 0x66: Variable-sized value
- Property 0x67: Enumeration value
- Property 0x68: 8-bit integer value
- Property 0x69: 32-bit integer value
- Property 0x6A: 32-bit integer value
- Property 0x6E: String value (70 bytes)
- Property 0x6F: String value (50 bytes)
- Property 0x70: String value (90 bytes)
- Property 0x71: String value (25 bytes)
- Property 0x74: 8-bit integer value
- Property 0x76: 8-bit integer value
- Property 0x8B: String value (2 bytes)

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
