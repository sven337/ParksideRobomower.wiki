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


# Dumping firmware

Get a cheap st-link clone.

# Firmware architecture
