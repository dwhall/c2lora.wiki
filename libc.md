Nim compiles to C or C++.  We also configure Nim's compiler to use `arm-none-eabi-gcc` to compile to the ARM 32-bit target.  Next we link to a `libc` implementation to get low level procedures that implement C's standard library, `stdlib.h and friends`.  This page documents the libc implementations we considered, lists the important things we learned about them and our factors in deciding which to use.

* Nim has its own TLSF allocator that claims to be real-time performant.

# Snapshot

Most of this table comes from [2].

|Feature|Newlib|picolibc|nanolib(Newlib-nano)|dietlibc|EmbeddedArtistry|
|----|----|----|----|----|----|
|Primary Goal|Portability, Embedded|Size & Balance(Embedded)|Extreme Size (via Newlib)|Minimum Size (Linux Static)|Portability, quick bring-up|
|Size|Medium-Large (configurable)|Small-Medium|Very Small|Extremely Small|TBD|
|Platform|Bare-metal, RTOS, Linux|Bare-metal, RTOS, Linux|Bare-metal, RTOS (via Newlib)|Primarily Linux|Bare-metal, RTOS|
|Syscalls|Stubs (needs implementation)|Stubs (needs implementation)|Stubs (via Newlib)|Direct Linux Syscalls|TBD|
|Compliance|Good C/POSIX subset|Good C/POSIX subset|Reduced (feature removal)|Minimalist, Linux-centric|TBD|
|Build System|Autotools/Make|Meson|Part of Toolchain (GCC specs)|Make|Meson|
|Key Advantage|Maturity, Portability|Size/Feature Balance, Modern|Tiny size via toolchain flag|Smallest static Linux bins|TBD|


# [Embedded Artistry](https://github.com/embeddedartistry/libc)

* their blurb "libc targeted for embedded systems usage. Reduced set of functionality (due to embedded nature). Chosen for portability and quick bringup."
* provides a complete-enough implementation to compile and link clang's libc++ and libc++abi
* does NOT include `alloc`, `free`
* uses the [Meson](https://mesonbuild.com/) build system.  Download the .msi [here](https://github.com/mesonbuild/meson/releases) 

# [Newlib](https://sourceware.org/newlib/)

* From their front page: Newlib is a C library intended for use on embedded systems. Newlib is only available in source form. It can be compiled for a wide array of processors, and will usually work on any architecture with the addition of a few low-level routines.
* Under development since 1999.

# References

1) [C Runtime](https://www.inferara.com/en/blog/c-runtime/)
2) [Choosing libc](https://medium.com/@inferara/choosing-the-right-c-library-for-embedded-systems-newlib-picolibc-nanolib-and-dietlibc-8366a4701355)
3) [keithp.com/blogs/embedded-arm-libc](https://keithp.com/blogs/embedded-arm-libc/)
