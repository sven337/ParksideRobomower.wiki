 Random notes from RE.

Parkside PMRA 20-Li B2, purchased from Lidl for about 230€.
First impression, this is a nice deal. 
Disassembly instructions are somewhere on the web, XXX place link here

# Hardware description

## MCU
Motherboard contains 5 MCUs. The main MCU is a GD32F303ZET6.
[GD Datasheet](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20240403/GD32F303xx_Datasheet_Rev3.0.pdf)
[GD User manual](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20240407/GD32F30x_User_Manual_Rev3.0.pdf)

It is similar, but not equivalent at all, to a STM32F103, in fact a lot of the software is based on the ST Peripheral library.
[STM32F103 reference manual](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

##  Communication ports

### UART
The board contains a "UART1" port which is what the name implies. On my version (unlike the A1), it is populated with a connector that exposes a more common JST XH connector on the other side. Buy [JST XH connectors](https://www.aliexpress.com/item/1005005811950799.html) to make your life easier.

The pinout is, left to right: 
yellow green black red
TX RX GND 3.3V

115200 8n1
Connect, start the board and you can see some logging. More on this below.
The rt-thread build on this robot exposes a shell called [Finsh](https://github.com/RT-Thread/rtthread-manual-doc/blob/master/finsh/finsh.md) but the OEM has modified the finsh_getchar function to eat everything you type and instead recognize a "cheat code" sequence "(KS)" (also CS and JS) which spawns a thread called "info" and dumps some data I have not yet figured out. More on that later.

Some firmware hacks make it possible to enable the Finsh shell and dump some info (below).

### Serial-wire debug (SWD)

This is like JTAG, but different. Get yourself a cheap st-link clone. This can be used to dump firmwares.
This is connector "U2" on the board, again populated on the B2 version with a connector-to-connector cable that exposes a JST XH connector.

The pinout is:
black red yellow green blue
? SWCLK SWDIO GND 3.3V
(? may be nRST but I have not checked)
# Dumping firmware

Get a cheap st-link clone. Hook it up.
Then:
 ```
st-flash read ram.bin 0x20000000 0x10000
 st-flash read firmware.bin 0x08000000 0x80000
```

The other MCUs seem to expose a SWD port also.

# Firmware architecture
