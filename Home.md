# Sayma Smart Arbitrary Waveform Generator 

Sayma is a smart arbitrary waveform generator, providing 8 channels of 1.2 GSPS 16-bit DACs (2.4 GHz DAC clock) and 125 MSPS 16-bit ADCs. It consists of an AMC, providing the high-speed digital logic, and a RTM, holding the data converters and analog components.


|PCB | design files | schematics | manual |
|----|--------------|------------|--------|
|Sayma_AMC | [ARTIQ_EE/PCB_Sayma_AMC](https://github.com/sinara-hw/sinara/blob/master/ARTIQ_EE/SAYMA_AMC.pdf) | [here](https://github.com/sinara-hw/sinara/blob/master/ARTIQ_EE/SAYMA_AMC.pdf) | [link](https://github.com/m-labs/sinara/files/1770866/SaymaAMC.pdf) |
|Sayma_RTM | [ARTIQ_EE/PCB_Sayma_RTM](https://github.com/m-labs/sinara/tree/master/ARTIQ_EE/PCB_Sayma_RTM) | [here](https://github.com/m-labs/sinara/blob/master/ARTIQ_EE/Sayma_RTM.pdf) | [link](https://github.com/m-labs/sinara/files/1708297/SaymaRTM.pdf) |

The PCBs are double width, mid height AMC module. 

The schematics and layout are made with Mentor Xpedition. There is a free viewer: [visECAD Viewer](https://www.mentor.com/pcb/downloads/visecad-viewer/). 

## Sayma AMC
![](https://raw.githubusercontent.com/wiki/sinara-hw/meta/images/Sayma_AMC_rev1.0_front.jpg)


# Features

* May be used in a uTCA rack or stand-alone operation with fibre-based DRTIO link
* Analog input and output front-ends provided by plug-in [analog front-end modules](SaymaAFE) (eg BaseMod) for maximum flexibility.
* Extremely flexible [clocking options](SinaraClocking)
* Flexible feedback to SAWG parameters planned. Specification [here](Servo).

## Key AMC Components
* **FPGA**: XCKU040-1FFVA1156C Kintex Ultrascale, 520 I/O, 530K Logic Cells, Speed Grade 1, 20 GTH transceivers (up to 16.3 Gb/s) -- motivation for this FPGA choice is [here](https://github.com/m-labs/sinara/wiki/artiq_hardware#recommendation)
* **DRAM**: MT41K256M16TW-107:P, DDR3, 32 MB x 16 x 8 banks = 4 GB
* **clock recovery**: Si5324 is a precision clock multiplier and jitter attenuator

## Transceiver/connector usage

* SFP1: DRTIO downstream
* SFP2: DRTIO downstream
* SATA1: DRTIO upstream (different bitstream probably)
* SATA2 (swapped): DRTIO downstream
* FAT_PIPE1 (FABRICD): DRTIO upstream
* FAT_PIPE2 (FABRICE): not used
* FMC:
  * LA: FMC DIO32: TTL IO

### Front Panel LEDs
Front of board components: SMA USB/button SMA SFP SFP SMA FMC. Several 
LEDs lie under SFPs (left to right). 
- LD3: user defined "SFP2"
- LD6: red if MMC is in error state (set by MMC)
- LD20: LINK_UP (set by MAX24287) 
- LD18: MII1_MODE
- LD2: user defined "SFP2"
- LD5: user defined "SFP1"
- LD19: user defined


### Debug Tools	

Sayma_AMC and Sayma_RTM have several RF debug ports. Use low-profile 90-deg adapters for debugging in chassis. 	
* __U.FL__: U.FL to  SMA adapter like the L-COM CA-UFLSBQC20. 	
* __SMP__: SMP to SMA adapter like CentricRF C574-086-12. 	
* __clock__: 1.2 GHz differential clock LVPECL; use 180 deg power splitter from eg MiniCircuits

## MMC Related

### Building OpenMMC Firmware For Sayma
```
mmc-firmware$ make
```

### Flashing MMC
The following steps do not require any physical modifications to Sayma v1 PCB. 
- Hardware: NXP LPCXpresso LPC-Link 2 Rev B, ribbon cable 
- Software: LPCXpresso (obtained from NXP website, Linux or Windows)
- Steps:
    - connect NXP J7 header -- ribbon -- AMC
    - connect USB to PC
        - on Linux: dmesg shows LPC-LINK2… /dev/ttyACM0	
    - create "New Project" for LPC1776. 
    - select program Flash icon (grey on right side)
    - select program Flash memory and file ```build/out/openMMC.axf```
    - no need to specify base address

### Flashing MMC with Flash Magic:
`mmc-firmware/build/out$ arm-none-eabi-objcopy -I binary -O ihex openMMC.bin openMMC.hex`

![](https://user-images.githubusercontent.com/11598020/38621736-c32fa116-3da1-11e8-9725-d01b5da09adb.png)

Flash `openMMC.hex` file generated with command above. Choose last COM port that shows up in Device Manager, when you connect USB to Sayma. Close all other terminals, that have this COM port open.

## MMC Terminal
The fourth serial interface exposed by Sayma over USB is MMC Console. How to use it is discussed [here](https://github.com/sinara-hw/sinara/issues/358#issuecomment-380463815) and [here](https://github.com/sinara-hw/sinara/issues/521#issuecomment-371195293). The MMC terminal works in FlashMagic and Terminalbpp, both on Windows. 

- 115200 8N1
- no hardware handshaking (CTS, RTS disabled)

Note that this does not work under Linux without making a board modification. See [link](https://github.com/sinara-hw/sinara/issues/542). 
