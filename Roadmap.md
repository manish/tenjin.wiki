# Roadmap

Tenjin OS is built in small steps, to learn how operating systems work from
the inside. Each step adds one idea and ends with something you can see
working.

- **Architecture:** arm64 (AArch64), on QEMU's `virt` board
- **How it runs:** QEMU inside a Podman container

The first milestone (step 8) is a kernel that boots, reads what you type,
powers off on `/exit`, and resets on `/reboot`.

## Part 1: Boot and talk

| # | Build | Concept |
|---|---|---|
| 1 | The smallest kernel QEMU will load. It just halts in a loop. | Toolchain, linker script, load address |
| 2 | Boot assembly: set up a stack, clear uninitialized memory, jump into the kernel | What compiled code needs before it can run |
| 3 | Print one character by writing to the serial chip's (PL011) address | Memory-mapped I/O |
| 4 | Print strings and hex numbers | Build your debugging tools first |
| 5 | Read a character by checking the serial chip in a loop | Polling |
| 6 | Line editing: echo, backspace, Enter | How terminals work |
| 7 | Shell with `/exit` and `/reboot` using PSCI | Firmware calls, the `hvc` instruction |
| 8 | Run it inside a Podman container | Packaging |

## Part 2: The CPU and exceptions

| # | Build | Concept |
|---|---|---|
| 9 | Read which exception level you're in, and move to EL1 if started higher | Privilege levels (exception levels) |
| 10 | Exception vector table; crash on purpose by reading a bad address, and print why | What a CPU does when something goes wrong |
| 11 | Save and restore all registers around an exception | Trap frames, resuming interrupted code |

## Part 3: Interrupts and time

| # | Build | Concept |
|---|---|---|
| 12 | Set up the GIC, the interrupt controller | How device signals reach the CPU |
| 13 | Keyboard input by interrupt instead of polling | Interrupt-driven I/O |
| 14 | A ring buffer between the interrupt handler and the shell | Producer/consumer |
| 15 | A timer tick every 10 ms and an `uptime` command | Timer interrupts |

## Part 4: Memory

| # | Build | Concept |
|---|---|---|
| 16 | Read the device tree to find how much RAM there is | Discovering hardware |
| 17 | Physical page allocator: hand out and take back 4 KB pages | Physical memory management |
| 18 | A small heap (`kmalloc` / `kfree`) on top of it | Allocators |
| 19 | Page tables mapping memory 1:1, then turn on the MMU | Address translation |
| 20 | Separate the kernel's own address range; mark device memory differently from RAM | Address space layout, memory types, caches |
| 21 | Catch page faults; add a guard page that catches stack overflow | Memory protection |

## Part 5: Threads and scheduling

| # | Build | Concept |
|---|---|---|
| 22 | Two kernel threads that hand over the CPU by calling `yield` | Context switching, cooperative multitasking |
| 23 | A run queue and round-robin scheduler | Scheduling |
| 24 | The timer forcibly switches threads | Preemption |
| 25 | A thread sleeps until a key arrives, instead of spinning | Blocking, wait queues |
| 26 | Show a race condition, then fix it with a lock | Concurrency, spinlocks |

## Part 6: User programs

| # | Build | Concept |
|---|---|---|
| 27 | Run a tiny program at EL0 with its own page table | User mode, separate address spaces |
| 28 | System calls with `svc`: `write`, `read`, `exit` | The kernel/user boundary |
| 29 | Move the shell into a user program the kernel loads from an ELF file built into the kernel | Program loading |
| 30 | Start, exit and wait for multiple processes | The process lifecycle |

## Later

- A virtual disk (virtio-blk) and a simple filesystem
- Multiple CPU cores
- A second architecture (amd64), to separate what every OS does from what one CPU needs

## References

- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/): free textbook on the concepts
- [xv6](https://github.com/mit-pdos/xv6-riscv): MIT's small teaching OS
- [OSDev wiki](https://wiki.osdev.org/): hardware details
- Arm Architecture Reference Manual (Armv8-A): the CPU itself
