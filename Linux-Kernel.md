The basic boot process of a PC involves a sequence of steps that occur when the computer is powered on, transitioning from hardware initialization to loading the operating system (OS). Below is a simplified breakdown of the boot process:

![image](https://github.com/user-attachments/assets/12816da7-323a-4515-be58-6b726b7b2b7f)

1. Power On
When the PC is powered on, the power supply sends power to the motherboard, CPU, and other components.
2. POST (Power-On Self Test)
The BIOS/UEFI firmware on the motherboard starts running the POST process to test basic hardware like the CPU, memory (RAM), keyboard, and other essential devices.
If any major hardware failure is detected (like missing RAM), the BIOS/UEFI will alert the user through beep codes or error messages.
If no errors are found, the process continues.
3. BIOS/UEFI Initialization
The BIOS/UEFI firmware, which is stored in non-volatile memory (typically a chip on the motherboard), is responsible for low-level hardware initialization and configuration.
BIOS/UEFI settings, like boot order, can be accessed and modified during this phase (usually by pressing a key like F2, Delete, or Esc during startup).
4. Boot Device Selection
The BIOS/UEFI checks the boot order (which is set in BIOS/UEFI settings) and identifies the device from which to boot, such as a hard drive, SSD, or USB drive.
It searches for a bootable operating system on the selected devices.
5. Loading the Bootloader
Once a bootable device is found, the BIOS/UEFI transfers control to the bootloader on the selected device.
For Windows: The bootloader is typically stored in the Master Boot Record (MBR) or GUID Partition Table (GPT) on the primary drive.
For Linux: The bootloader could be GRUB (Grand Unified Bootloader) or another boot manager, also stored in the MBR/GPT.
6. Bootloader Executes
The bootloader is a small program responsible for loading the OS kernel into memory. It may also provide a menu if multiple operating systems are installed.
The bootloader loads the kernel into RAM and starts it.
7. Kernel Initialization
The operating system’s kernel is loaded into memory and begins initialization. This step involves:
Setting up memory management, process scheduling, hardware abstraction, and more.
Detecting hardware components like storage devices, networking interfaces, graphics cards, etc.
On Windows, this is where the Windows Kernel (ntoskrnl.exe) takes over. On Linux, the kernel would initialize services and drivers.
8. System Services and Drivers Loading
The kernel loads necessary system services (background processes) and hardware drivers to interface with the various components of the computer (e.g., video card, network card, etc.).
9. User Space Initialization (Login Prompt)
The kernel then transitions control to user-level processes, such as initializing system daemons, user interfaces, and other essential processes.
On Windows, this might be the Windows Logon screen, while on Linux, it could be a login prompt or graphical display manager.
10. Operating System Ready for Use
At this point, the operating system is fully loaded, and the user can interact with the computer, run programs, and access files.

The kernel is one of the most critical components of an operating system (OS) because it acts as the bridge between the hardware of the computer and the software applications running on it. 

The kernel code itself can be logically separated in core kernel code and device drivers code. Device drivers code is responsible of accessing particular devices while the core kernel code is generic. The core kernel can be further divided into multiple logical subsystems (e.g. file access, networking, process management, etc.). They are two types

1) Monolithic kernel: A monolithic kernel is one where there is no access protection between the various kernel subsystems and where public functions can be directly called between various subsystems.

![image](https://github.com/user-attachments/assets/be0330c6-cbcd-477c-adc3-f86a1a4c58e5)

2) Micro kernel: A micro-kernel is one where large parts of the kernel are protected from each-other, usually running as services in user space. Because significant parts of the kernel are now running in user mode, the remaining code that runs in kernel mode is significantly smaller, hence micro-kernel term.

![image](https://github.com/user-attachments/assets/755a906b-1105-4f3d-885e-869847f88145)

Address space:
* The physical address space refers to the way the RAM and device memories are visible on the memory bus. 
* The virtual address space (or sometimes just address space) refers to the way the CPU sees the memory when the virtual memory module is activated (sometime called protected mode or paging enabled). Related to the virtual address space there are two other terms that are often used: process (address) space and kernel (address) space.

![image](https://github.com/user-attachments/assets/400bd1f5-6705-40d6-9c58-700de417c5a9)

* Execution contexts: One of the most important jobs of the kernel is to service interrupts and to service them efficiently. The kernel executes in interrupt context when it runs as a result of an interrupt.

* Kernel stack: Each process has a kernel stack that is used to maintain the function call chain and local variables state while it is executing in kernel mode, as a result of a system call. The kernel stack is small (4KB - 12 KB) so the kernel developer has to avoid allocating large structures on stack or recursive calls that are not properly bounded.

* Asymmetric MultiProcessing (ASMP): Asymmetric MultiProcessing (ASMP) is a way of supporting multiple processors (cores) by a kernel, where a processor is dedicated to the kernel and all other processors run user space programs. 

* Symmetric MultiProcessing (SMP): As opposed to ASMP, in SMP mode the kernel can run on any of the existing processors, just as user processes.

# Linux Kernel
Within the kernel layer, Linux is composed of five major subsystems: the process scheduler (sched), the memory manager (mm), the virtual file system (vfs), the network interface (net), and the inter-process communication (ipc)
![image](https://github.com/user-attachments/assets/bd3ffcfc-449e-47d7-9f6a-76193190f6ed)


## Arch: 
It implements access to various hardware bits that are architecture or machine specific such as interrupt controller, SMP controllers, BUS controllers, exceptions and interrupt setup, virtual memory handling. It also implements architecture optimized functions (e.g. memcpy, string operations, etc.)

## Device drivers: 
The Linux kernel uses a unified device model whose purpose is to maintain internal data structures that reflect the state and structure of the system. Such information includes what devices are present, what is their status, what bus they are attached to, to what driver they are attached, etc. This information is essential for implementing system wide power management, as well as device discovery and dynamic device removal. Each subsystem has its own specific driver interface that is tailored to the devices it represents in order to make it easier to write correct drivers and to reduce code duplication. Linux supports one of the most diverse set of device drivers type, some examples are: TTY, serial, SCSI, fileystem, ethernet, USB, framebuffer, input, sound, etc.

## Process management:
Linux implements the standard Unix process management APIs such as fork(), exec(), wait(), as well as standard POSIX threads. However, Linux processes and threads are implemented particularly different than other kernels. There are no internal structures implementing processes or threads, instead there is a struct task_struct that describe an abstract scheduling unit called task. Interrupts allow hardware to communicate with the operating system. Linux distinguishes between slow and fast interrupts. A slow interrupt is a typical interrupt. Other interrupts are legal while they are being processed, and once processing has completed on a slow interrupt, Linux conducts business as usual, such as calling the scheduling algorithm. A timer interrupt is exemplary of a slow interrupt. A fast interrupt is one that is used for much less complex tasks, such as processing keyboard input. Other interrupts are disabled as they are being processed, unless explicitly enabled by the fast interrupt handler. The Linux OS uses a timer interrupt to fire off once every 10ms.

![image](https://github.com/user-attachments/assets/522a8a17-340f-41d3-b596-297726479bcf)


## Memory management:
* Management of the physical memory: allocating and freeing memory
* Management of the virtual memory: paging, swapping, demand paging, copy on write
* User services: user address space management (e.g. mmap(), brk(), shared memory)
* Kernel services: SL*B allocators, vmalloc

![image](https://github.com/user-attachments/assets/3a4dba50-aeaf-4c78-afa5-000577225e94)

The memory manager subsystem is composed of several source code modules; these can be decomposed by areas of responsibility into the following groups (shown in Figure 4):

* System Call Interface - this group of modules is responsible for presenting the services of the memory manager to user processes through a well-defined interface.
* Memory-Mapped Files (mmap) - this group of modules is responsible for supported memory-mapped file I/O.
* Swapfile Access (swap) - this group of modules controls memory swapping. These modules initiate page-in and page-out operations.
* Core Memory Manager (core) - these modules are responsible for the core memory manager functionality that is used by other kernel subsystems.
* Architecture Specific Modules- these modules provide a common interface to all supported hardware platforms. These modules execute commands to change the hardware MMU's virtual memory map, and provide a common means of notifying the rest of the memory-manager subsystem when a page fault occurs.

## Block I/O management:
The Linux Block I/O subsystem deals with reading and writing data from or to block devices: creating block I/O requests, transforming block I/O requests (e.g. for software RAID or LVM), merging and sorting the requests and scheduling them via various I/O schedulers to the block device drivers.
![image](https://github.com/user-attachments/assets/bed8214d-4b2f-494c-ac83-c1ba61e4f057)

## Virtual Filesystem Switch: 
The Linux Virtual Filesystem Switch implements common / generic filesystem code to reduce duplication in filesystem drivers. 

![image](https://github.com/user-attachments/assets/61a6dc19-60a5-4783-aa1b-c73e86132aa4)


## Networking stack:
![image](https://github.com/user-attachments/assets/c808df5b-4839-4aa6-b7bc-fa6d7d9ec537)

## Linux Security Modules:
* Security Enhancened Linux
* AppArmor
* Tomoyo
* Smack

### Ref:
1) https://linux-kernel-labs.github.io/refs/heads/master/lectures/intro.html
2) https://docs.huihoo.com/linux/kernel/a2/index.html
3) https://blog.bytebytego.com/p/ep88-linux-boot-process-explained
4) https://docs.huihoo.com/linux/kernel/a2/index.html
5) https://lkw.readthedocs.io/en/latest/doc/00_about_the_book.html