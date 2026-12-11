# Bootable x86 operating system (Operating Systems course)

A small 32-bit operating system that boots from a floppy image in QEMU, written in **x86 Assembly (NASM)** and **freestanding C++**, with no standard library.

> Course project (Operating Systems, University Center of Illizi, 2025–26). The boot sector, the switch to protected mode and the core kernel parts were written by me; I used AI assistance for some of the other parts, and I am rebuilding it step by step to master every piece.

## What it does
1. **Boot sector** (`boot/bootsect.asm`): loads the kernel from disk in 16-bit real mode, sets up the **GDT** and switches the CPU to **32-bit protected mode**.
2. **Kernel** (`kernel/`):
   - interrupts (IDT) and the PIC
   - drivers: screen, keyboard, timer
   - a page allocator
   - a process table with a **round-robin scheduler**
   - a **system call interface** and a **user program running in Ring 3**
   - an interactive command line with a calculator

## Build and run
Requirements: `make`, `nasm`, `qemu-system-x86_64`, and an `i686-elf` cross compiler (`g++`, `ld`).

```
make        # builds kernel.img (boot sector + kernel)
make run    # boots it in QEMU
```

No cross compiler? A prebuilt `kernel.img` is included. Boot it directly:

```
qemu-system-x86_64 -drive file=kernel.img,format=raw,if=floppy -m 256M
```

## Layout
| Path | What |
|---|---|
| `boot/` | boot sector, disk loading, GDT, switch to protected mode |
| `kernel/` | kernel entry, core, drivers, memory, processes, syscalls, shell |
| `link.ld` | linker script |
| `Makefile` | build and run |
