 Random notes from RE.

Parkside PMRA 20-Li B2, purchased from Lidl for about 230€.
First impression, this is a nice deal. 
Disassembly instructions are somewhere on the web, XXX place link here

I bricked that one so I purchased a PAMRS 1000 A1 in 2025 which seems to be the same thing but with a WBR3 Wifi chip in addition.

# Hardware description

## MCU
Motherboard contains 5 MCUs. The main MCU is a GD32F303ZET6.
[GD Datasheet](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20240403/GD32F303xx_Datasheet_Rev3.0.pdf)
[GD User manual](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20240407/GD32F30x_User_Manual_Rev3.0.pdf)

It is similar, but not equivalent at all, to a STM32F103, in fact a lot of the software is based on the ST Peripheral library.
[STM32F103 reference manual](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

## IMU

There are 3 variants of IMU supported (all talking on the SPI2 bus).
|WHO_AM_I register address | register value | name | datasheet link |
|--------------------------|----------------|------|----------------|
| 0x0F | 0x61 | ASM330LXH | https://hades.mech.northwestern.edu/images/d/df/ASM330LXH.pdf | 
| 0x75 | 0x12 | ICM-20602 | https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/ds-000176-icm-20602-v1.1.pdf |
| 0x00 | 0x0F | ??? | ??? | 

My (old and new) board has the first. The exact chip is not this one given some register that are used by the firmware but aren't in the datasheet. 

## Auxiliary MCUs
### Boundary wire sensor ("EM-sensor" in the code)
GD32E230 K6T6

Flash: 32 KB (0x08000000–0x08007FFF)
RAM: 6 KB (0x20000000–0x200017FF)

```
(gdb) dump binary memory boundary_wire_flash.bin 0x08000000 0x08008000
(gdb) dump binary memory boundary_wire_ram.bin   0x20000000 0x20001800
```

### Motor control MCUs (3 of them)

GD32E230 C8T6
Flash: 64 KB (0x08000000–0x0800FFFF)
RAM: 8 KB (0x20000000–0x20001FFF)

```
(gdb) dump binary memory motor_control_flash.bin 0x08000000 0x08010000
(gdb) dump binary memory motor_control_ram.bin   0x20000000 0x20002000
```

## LCD 

128x64 LCD. Must figure out how it's driven exactly.

##  Communication ports

### USB

Un-populated connector (on PMRA) for a UART-driven [CH376 USB module](https://www.mpja.com/download/ch376ds1.pdf). Used for flashing firmware and for factory testing.
Looks for "/REMSENOR.BIN" (sic, must be for perimeter wire sensor FW upgrade),  "/RMOTOR.BIN" and "/RMOWER.BIN".
Probably not useful when you have SWD. Looks like the CH376 has ability to upgrade the motor and EM sensor firmware - figure out how exactly.
 
### UART
The board contains a "UART1" port which is what the name implies. On my version (unlike the A1), it is populated with a connector that exposes a more common JST XH connector on the other side. Buy [JST XH connectors](https://www.aliexpress.com/item/1005005811950799.html) to make your life easier.

The pinout is, left to right: 
yellow green black red
TX RX GND 3.3V

115200 8n1
Connect, start the board and you can see some logging. More on this below.
The rt-thread build on this robot exposes a shell called [Finsh](https://github.com/RT-Thread/rtthread-manual-doc/blob/master/finsh/finsh.md) but the OEM has modified the finsh_getchar function to eat everything you type and instead recognize a "cheat code" sequence "(KS)" (also CS and JS) which spawns a thread called "info" and dumps some data I have not yet figured out. More on that later.

Some firmware hacks make it possible to enable the Finsh shell and dump some info (below).

The RX pin has a pull-up enabled, if you pull it down at startup for > 500ms the robot will enter factory testing mode.

### Serial-wire debug (SWD)

This is like JTAG, but different. Get yourself a cheap st-link clone. This can be used to dump firmwares.
This is connector "U2" on the board, again populated on the B2 version with a connector-to-connector cable that exposes a JST XH connector. Not populated on PAMRS.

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

The other MCUs seem to expose a SWD port also, but my ST-Link clone won't dump them with st-flash, I had to use Blackmagic debug application (BMDA). Need to build from Git.

```
(gdb) dump binary memory gd32f303zet6_flash.bin 0x08000000 0x08080000
(gdb) dump binary memory gd32f303zet6_ram.bin   0x20000000 0x20010000
```



Load these files in Ghidra at the right addresses.
You will need peripheral addresses to, for that you want to use SVD-Loader and the appropriate Gigadevice SVD file. It is incomplete but better than nothing. [CMSIS pack](https://gd32mcu.com/data/documents/pack/GigaDevice.GD32F30x_DFP.2.2.1.pack)
The .pack is actually a ZIP file, you want "GD32F30x_XD.svd"


# Firmware architecture

The firmware is based on the following open source components:
[OS: rt-thread](https://github.com/RT-Thread/rt-thread)
using the stm32f10x-HAL bsp in rt-thread (although I haven't been able to reproduce a 1:1 build, I came close enough)
STM32F10x_StdPeriph_Lib_V3.5.0 for peripherals
STM32F3SelfTest for self-testing bits

```
 *******  Self Test Library Init  *******

 Start-up CPU Test OK

 Start-up FLASH 32-bit CRC OK

 Control Flow Checkpoint 1 OK 

 Clock frequency OK 

 Control Flow Checkpoint 2 OK 

 CSR = 10000003
Software reset  

 \ | /
- RT -     Thread Operating System
 / | \     4.0.0 build Aug 12 2024
 2006 - 2018 Copyright by rt-thread team
mem init, heap begin address 0x2000b150, size 0x20010000
application_start!

rtc configure success...
W25Q32BV detection
```

rt-thread is a full OS providing concept of message queues, threads and so on.

## UART shell

rt-thread has a UART shell called finsh, but its finsh_getchar function (0x8031a90) is patched out to ignore everything except for "cheat codes" (KS) (CS) and (JS), which spawn an info thread.
https://www.rt-thread.io/document/site/programming-manual/finsh/finsh/
This can be restored to normal functionality with a quick firmware hack :
```
Num     Type           Disp Enb Address    What
7       breakpoint     keep y   0x08031b84 
	breakpoint already hit 231 times
        j *0x8031b88
        c
```

So that we bypass the overwriting of return value to 0.
```
        08031b84 00 20           movs       r0,#0x0
        08031b86 00 90           str        r0,[sp,#0x0]=>local_8
        08031b88 9d f8 00 00     ldrb.w     r0,[sp,#0x0]=>local_8
        08031b8c 08 bd           pop        {r3,pc}

```



The robot relies on many threads:
```
finsh >list_thread
                 pri  status      sp     stack size max used left tick  error
---------------- ---  ------- ---------- ----------  ------  ---------- ---
tshell            20  running 0x0000019c 0x00000800    34%   0x00000002 000
tidle0            31  ready   0x00000054 0x00000100    45%   0x0000000e 000
upgrade           11  suspend 0x00000078 0x00000800    13%   0x00000004 000
app               10  suspend 0x0000007c 0x00000480    27%   0x00000003 000
business           7  suspend 0x0000007c 0x00000400    21%   0x00000003 000
motion             6  suspend 0x00000070 0x00000400    14%   0x00000005 000
rtc               12  suspend 0x00000070 0x00000400    17%   0x00000005 000
Updata             5  suspend 0x00000070 0x00000400    22%   0x00000005 000
MOTOR              2  suspend 0x0000008c 0x00000600    10%   0x00000005 000
Ui                 9  suspend 0x00000088 0x00000800    15%   0x0000000e 000
navigation         1  suspend 0x000000c8 0x00000600    21%   0x00000004 000
SystemStatus       8  suspend 0x0000007c 0x00000400    28%   0x00000001 000
msh >list_sem
                 v   suspend thread
---------------- --- --------------
sem11            001 0
sem10            001 0
sem09            001 0
sem08            001 0
sem07            001 0
sem06            001 0
sem05            001 0
sem04            001 0
sem03            001 0
sem02            001 0
sem01            001 0
sem00            001 0
shrx             000 0
heap             001 0
msh >list_mutex
                   owner  hold suspend thread
---------------- -------- ---- --------------
spi_dev          P       0000 0
spi_bus_2        P       0000 0
fslock           P       0000 0
msh >list_timer
                  periodic   timeout       flag
---------------- ---------- ---------- -----------
tim08            0x0001d4c0 0x00000000 deactivated
tim06            0x000005dc 0x00000000 deactivated
tim07            0x000000fa 0x00000000 deactivated
tim09            0x000000c8 0x00712cd0 activated
tim03            0x00002710 0x00000000 deactivated
tim02            0x0000ea60 0x00000000 deactivated
tim04            0x000007d0 0x00000000 deactivated
tim01            0x000493e0 0x00000000 deactivated
tim00            0x000000c8 0x00000000 deactivated
tshell           0x00000000 0x00000000 deactivated
tidle0           0x00000000 0x00000000 deactivated
upgrade          0x000003e8 0x00712da4 activated
app              0x0000000a 0x00712c5a activated
business         0x00000014 0x00712c59 activated
motion           0x00000028 0x00712c59 activated
rtc              0x000003e8 0x00712e72 activated
Updata           0x0000000a 0x00712c64 activated
MOTOR            0x0000000a 0x00712c63 activated
Ui               0x0000003c 0x00712c76 activated
navigation       0x0000000a 0x00712c6a activated
SystemStatus     0x0000000a 0x00712c70 activated
current tick:0x00712c68
msh >list_device
                         type         ref count
---------------- -------------------- ----------
spi_flash        Block Device         1       
spi_dev          SPI Device           0       
spi_bus_2        SPI Bus              0       
rtc              RTC                  1       
key              Miscellaneous Device 1       
pwm              Miscellaneous Device 1       
adc              Miscellaneous Device 1       
mn_lcd           Graphic Device       1       
wdg              Miscellaneous Device 1       
pin              Miscellaneous Device 0       
uart5            Character Device     1       
uart2            Character Device     1       
uart3            Character Device     1       
uart4            Character Device     1       
uart1            Character Device     2 

```

(Missing from the above are the data queues, 10 of them are used by the robot and they seem to be the primary means of communication between the different threads)

## UART mapping
| UART | usage |
|------|-------|
|UART1 | debug port
|UART2 | motors 
|UART3 | wifi tuya
|UART4 | CH376
|UART5 | ??


