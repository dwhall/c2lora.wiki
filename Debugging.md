## Preliminary info

* The RAK4631 Expansion Board has a 5-pin header for SWD to the nRF52
* Two ideas for an affordable USB-SWD adapter [compatible with OpenOCD](https://openocd.org/doc/html/Debug-Adapter-Hardware.html#Debug-Adapter-Hardware):
    - [Adafruit FT232H](https://www.adafruit.com/product/2264)
    - [ST-Link from Nucleo](https://www.st.com/en/evaluation-tools/nucleo-f446re.html)
* Notes:
    - https://www.allaboutcircuits.com/technical-articles/getting-started-with-openocd-using-ft2232h-adapter-for-swd-debugging/

## Bootstrap programmer

A US$10 clone of an ST-Linkv2 can be found at many online marketplaces.

## BMP on Blackpill

### Context
Using a stm32f411ce "blackpill" board, you can make an effective gdb remote for embedded targets using Black Magic Debug Software.

The prebuilt software for this board is linked below. For steps to build this firmware yourself, see the 'Build BlackMagic on Windows11' section and use 'cross-file/blackpill-f411ce.ini' for the cross-file argument.

[Download Bootloader](files/blackmagic_blackpill_f411ce_bootloader.bin)

[Download Firmware](files/blackmagic_blackpill_f411ce_firmware.bin)

### Flash Black Magic Debug to the Blackpill:

In order to flash the bootloader, use a AITRIP ST-Link V2 Emulator or similar ST-Link emulator connected to the debug headers of the blackpill with pins SWCLK, SWDIO, 3.3v, and GND. Next we must install STM32CubeProgrammer (see 'Update ST-Link Firmware' for installation steps). With your ST-link device plugged into your development machine, and the blackpill connected with debug headers, run the following commands:

```
.\STM32_Programmer_CLI.exe -c port=SWD freq=4000 mode=NORMAL -w "Path\to\blackmagic_blackpill_f411ce_bootloader.bin" 0x08000000 -v -rst
.\STM32_Programmer_CLI.exe -c port=SWD freq=4000 mode=NORMAL -w "Path\to\blackmagic_blackpill_f411ce_firmware.bin" 0x08004000 -v -rst
```

Once completed sucessfully, the blackpill should have a static blue light lit.

Now plugging in the blackpill to your development machine with USB should result in 2 USB COM devices being detected. From a terminal run:

```
arm-none-eabi-gdb
target extended-remote ## OS dependant COM port syntax ##
```

The OS dependant COM port syntax refers to selecting one of the two COM ports associated with the blackpill. On windows this looks like \\.\COM6 for example. Pick the COM port that does not give "time out" errors.

Now you should be able to run `monitor version` from the gdb interface to fully verify the blackpill accepted the black magic software.

### Connect the NRF52 to the Blackpill:
```mermaid
flowchart TB

%% nRF52
subgraph NRF[" nRF52 "]
    direction TB
    NRF_TOP[ ]
    NRF_IN1[SWCLK]
    NRF_IN2[SWDIO]
    NRF_IN3[GND]
    NRF_IN4[3.3v]
    NRF_IN5[RST]

    NRF_TOP ~~~ NRF_IN1 ~~~ NRF_IN2 ~~~ NRF_IN3 ~~~ NRF_IN4 ~~~ NRF_IN5
end

%% Blackpill
subgraph BP[" Blackpill Debugger "]
    direction TB
    BP_TOP[ ]
    BP_OUT1[PB8]
    BP_OUT2[PB9]
    BP_OUT3[G]
    BP_OUT4[3.3v]
    BP_OUT5[PA5]

    BP_TOP ~~~ BP_OUT1 ~~~ BP_OUT2 ~~~ BP_OUT3 ~~~ BP_OUT4 ~~~ BP_OUT5
end

%% Signal connections
BP_OUT1 --> NRF_IN1
BP_OUT2 --> NRF_IN2
BP_OUT3 --> NRF_IN3
BP_OUT4 --> NRF_IN4
BP_OUT5 --> NRF_IN5

%% Signal connections
BP_PWR((USB Power + Data)) --> BP
NRF_PWR((USB Power)) --> NRF

%% Styling
style BP fill:#1e2424,stroke:#333,stroke-width:2px
style NRF fill:#253018,stroke:#333,stroke-width:2px
style BP_TOP fill:none,stroke:none
style NRF_TOP fill:none,stroke:none
```

### Debugging the NRF52 with the Blackpill:

Run:
```
arm-none-eabi-gdb ## path to current .elf for bin on nrf ##
target extended-remote ## OS dependant COM port syntax ##
monitor connect_rst disable
monitor swd_scan
```

You should see scan results that look like:

```
Available Targets:
NO. Att Driver
 1      nRF52 M4
 2      nRF52 Access Port
```

Then lastly attach to the device number associated with the M4. For the output above this would be:

```
attach 1
```

## ST-Link

I have an old Nucleo board with a built-in ST-Link.  REMOVE BOTH JUMPERS from CN2 so that the CN4 header can do SWD to off-board targets.  Here's the pinout:

<img width="685" height="483" alt="ceaddead685e6219f5c5d5c8eb57979991978816" src="https://github.com/user-attachments/assets/b724872b-cd72-4d39-83d2-3f80c199163b" />

The ST-Link can be used in three ways:
1) use openOCD to drive it.  I find this difficult to use unless I let PlatformIO do all the work.
2) re-flash the ST-Link with BlackMagic (BMP) firmware.
3) Use the ST-Link with up-to-date firmware with the BlackMagic desktop app.

The rest of this section explains how to do #3.  Here's background info:
https://github.com/blackmagic-debug/blackmagic/blob/main/src/platforms/stlink/README.md

### Update ST-Link Firmware

* download: https://www.st.com/en/development-tools/stm32cubeprog.html?dl=redirect
* unzip, install
* run STM32CubeProgrammer.exe
* [Firmware upgrade] button on far right 3/4 of the way down

### Build BlackMagic on Windows11 (for ST-Link and Desktop)

```
# Install meson and ninja build tools
> python3 -m pip instlal meson
> winget install Ninja-build.Ninja

> git clone https://github.com/blackmagic-debug/blackmagic.git
> cd blackmagic
blackmagic> meson setup build --cross-file cross-file\stlink.ini
blackmagic> meson compile -C build
blackmagic> dir build

> ...
> 12/18/2025  22:24         2,640,571 blackmagic.exe
> 12/18/2025  22:24           113,252 blackmagic_stlink_firmware.bin
> 12/18/2025  22:24         1,159,496 blackmagic_stlink_firmware.elf
> ...
```