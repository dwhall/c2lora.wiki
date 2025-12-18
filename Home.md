# c2lora - Codec 2 digital voice over LoRa radio

## Status

* Getting started: we're compiling Nim to .elf and .bin; but it doesn't yet appear to run.

## Milestones ( ✓ = done )

* start writing/wrapping drivers:
> * RTC
> * GPIO
* see if we can get a gdb debug channel (USB? SWD? ...)
* ✓ blink an LED
* ✓ establish a bootloader ([Adafruit nRF52](https://github.com/adafruit/Adafruit_nRF52_Bootloader)-derived bootloader was pre-installed
* ✓ get `arm-none-eabi-gcc` cross-compile build working.
* ✓ get an SVD file for the nRF52840, run [minisvd2nim](https://github.com/dwhall/minisvd2nim) on it.

## Goals

* Create a real-time embedded software project in [Nim](https://nim-lang.org/).
* Use the [Awsm framework](https://github.com/dwhall/awsm) for event-driven concurrency.
* Create a hardware-accelerated scheduler.
* Stream digital voice over LoRa radio packets (not necessarily real time).

## Platform

* [Hardware](https://github.com/dwhall/c2lora/wiki/Hardware)
* [Armv7m Architecture Reference Manual](https://developer.arm.com/documentation/ddi0403/latest)
* [ARM Cortex-M4 Technical Reference Manual r0p1](https://documentation-service.arm.com/static/5fce431be167456a35b36ade)
* [Nordic nRF52840 Product Specification v1.11](https://docs-be.nordicsemi.com/bundle/ps_nrf52840/attach/nRF52840_PS_v1.11.pdf?_LANG=enus)
* SDK: [nRF5_SDK_17.1.0_ddde560.zip](https://www.nordicsemi.com/Products/nRF52840/Compatible-downloads#infotabs)
* [RAK4631 UF2 Bootloader](https://github.com/RAKWireless/WisBlock/tree/master/bootloader/RAK4630)
* Notes:
    - [Cortex-M4 LL Details](https://tonyfu97.github.io/ARM-Cortex-M4/)

## Development environment

* git 2.51 or later
* [github repo](https://github.com/dwhall/c2lora/)
* [Nim 2.2.0](https://nim-lang.org/install.html) or later
* [ARM GNU Toolchain Version 14.3.Rel1](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
    - pick a file from the section "ARM AArch32 bare-metal target (arm-none-eabi)"
    - provides a GCC 14.3 cross-compiler
    - nim has better interop with gcc than clang
* Coding style guidance (in order)(aberration tolerated when consistent or appealing):
    1) [nph](https://github.com/arnetheduck/nph); let the tool do the formatting
    2) [nep1](https://nim-lang.org/docs/nep1.html)
    3) [Status style guide](https://status-im.github.io/nim-style-guide/00_introduction.html)

## Debugging

* The RAK4631 Expansion Board has a 5-pin header for SWD.
* Two ideas for an affordable USB-SWD adapter [compatible with OpenOCD](https://openocd.org/doc/html/Debug-Adapter-Hardware.html#Debug-Adapter-Hardware):
    - [Adafruit FT232H](https://www.adafruit.com/product/2264)
    - [ST-Link from Nucleo](https://www.st.com/en/evaluation-tools/nucleo-f446re.html)
* Notes:
    - https://www.allaboutcircuits.com/technical-articles/getting-started-with-openocd-using-ft2232h-adapter-for-swd-debugging/

## Software components

* [libc](https://github.com/dwhall/c2lora/wiki/libc)
