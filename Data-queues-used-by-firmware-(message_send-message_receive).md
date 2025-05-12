The firmware uses rt_data_queues for handling communication between the different threads.
There are 10 data queues. Functions message_send and message_receive are what is used.

The data queue array lives at 0x20006A10 in my build.
message_send seems to always push 4 bytes. message_receive seems to have a variable receive len (??).
The callers to message_send pass more than 4 bytes so wtf.

The message seems to be a uint.
# Data queues
| Data queue ID | Used by thread |
|---------------|----------------|
| 0 | SystemStatus (SystemStatus_thread_entry)
|   1 | motor (Motor_Task)|
|   2 | navigation (navigation_thread_entry)|
|   3 | Updata (Updata_thread_entry) |
|   4 | motion (motion_thread_entry) |
|   5 | business (business_thread_entry)|
|   6 | UI (ui_thread_entry)|
|   7 | app (app_thread_entry)|
|   8 | ? |
|   9 | _unused_|
|   10 | info_thread (info_thread_entry), created by cheat code (KS) only |

# Message IDs

| Message ID | Used on pipe ID | meaning | function |
|------------| --------------- | --------| -------- |
| 0x606 | 5 | ?? | 800D9A0 |
0x113 | 0 || 
0x108 | 0 |navigation thread IMU init error?||
0x306 | 2 ||FUN_080382b0
0x307 | 2 || FUN_080382b0
0x900-0x906, 0x908 | 10 || FUN_0802fa50|
0x907 | 10 | PIN code correct | validate_pin_and_process|
0x401 | 3 | Is rain mode enabled? | save_rain_sensor_setting
0x402, 0x404  | 3 | | 080499A8 |
0x403 | 3 | store rt_tick_get() at 0x200004BC | 080499A8
0x500 - 0x508 | 4 | | 08035E94 (0x508 specific to new version)
0x200 | 1 | motor stop (command 3) ||
0x201 | 1 | motor command: set speed (-4000...4000) (command 2) ||
0x202 | 1 | motor request status? (command 5)||
0x203 | 1 | disable motor control ||
0xa03 | 8 | ? ||
0xa04 | 8 | mower was locked after too many wrong PINs ||
0x704 | 6 | notify key press index | 
0x705 | 6 | change work time or rain mode | 1st byte: command (10=hedgehog, 9=rain mode, 6=appointment/schedule, 2=work time), 2nd byte: depends on command
0x70e | 6 | notify wifi cloud status | 08017a16
0x725 | 6 | notify start of USB firmware upgrade | 080223b8
0x803 | 7 | after config is written to flash | write_robot_config_to_flash
0x809 | 7 | error message | contains the modal error ID 0-31
0x80c | 7 | battery level | battery level in pct, will trigger Tuya reporting on dpId 6 