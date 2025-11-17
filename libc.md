Nim compiles to C or C++.  We also configure Nim's compiler to use `arm-none-eabi-gcc` to compile to the ARM 32-bit target.  Next we link to a `libc` implementation to get low level procedures that implement C's standard library, `stdlib.h and friends`.  This page documents the libc implementations we considered, lists the important things we learned about them and our factors in deciding which to use.

* Nim has its own TLSF allocator that claims to be real-time performant.

# [Embedded Artistry](https://github.com/embeddedartistry/libc)

* their blurb "libc targeted for embedded systems usage. Reduced set of functionality (due to embedded nature). Chosen for portability and quick bringup."
* provides a complete-enough implementation to compile and link clang's libc++ and libc++abi
* does NOT include `alloc`, `free`
* uses the [Meson](https://mesonbuild.com/) build system.  Download the .msi [here](https://github.com/mesonbuild/meson/releases) 