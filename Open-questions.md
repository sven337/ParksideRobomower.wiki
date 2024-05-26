- When powered through SWD or UART with 3.3V, the MCU will start, but if you press the START key on the LCD, the LCD will power up, display "Welcome", "Input PIN", and then the robot will reset.
Why?
   - power may be too low from these devices
   - hooking up a 14.4V battery does not work either

- Try to re-flash firmware with a proper hack to enable the finsh shell

- What about the ESP32? Compare to PMRDA (big brother) firmware to see how it's hooked up, see if we can add it

- Dump motor control and wire firmware
   - st-link sees no chip on the corresponding SWD ports...

- Figure out what goes in the EEPROM exactly
- Run this robot in my garden to check how good it actually is