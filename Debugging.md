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