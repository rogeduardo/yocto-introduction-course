# Homework - notes.md

## Toolchain
- Bootlin AArch64 Linux: aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0

## Build Command
- -fPIC: for the compiler generate code will work in any loaded memory address. Was necessary in shared libraries because it is not known in advance where the library will be located within the address space.
- -L. : where to find libraries at compile time
- -lmessage : which library use to compile (libmessage.so)
- -Wl,-rpath,'$$ORIGIN': inform the linker which path the binary will use at execution (RPATH).

## Runtime-loader choice
- Use same binary directory ($ORIGIN)

## file and readelf
- File named "file" have the output for file command
- File named "readelf" have the output for aarch64-linux-readelf command