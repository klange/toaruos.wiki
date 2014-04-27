If you are looking for a project to work on for とあるOS, this is the place.

# Kernel Projects

## Driver Projects

### Network Drivers
Build a driver for a network card, finish the port of lwip, or build a new, in-house networking stack.

### USB Stack
Build a USB stack and generic drivers for keyboards / mice.

## Ports

### Make the kernel portable at all
The kernel is very, very single-core-x86-specific at the moment. Porting requires some major architectural changes. Breaking out all of the x86/PC-specific parts is a project in and of itself.

### ARM port
Port the kernel to an ARM development board.

#### Sub-project: Raspberry Pi port
There is a broken, incomplete, unmaintained port to RPi. Either finish it, or start a new one.

### x86-64 port
Port the kernel to x86-64.

### SMP support
Currently, a lot of the kernel assumes a single CPU. Enable SMP support in the kernel.

## Other

### Finish EXT2 filesystem
The current ext2 filesystem module is missing write support. Finish the filesystem module.

### Implement Unix Pipes
The kernel provides "pipes" that are not Unix pipes - they're more like VFS-compatible ring buffers. Implement Unix pipes and make the pipe syscalls use them instead. This may or may not depend on additions to the VFS, I am not sure.

### Make process stick around as zombies until collected by `wait`
Essentially, we do a silly reaping thing at the moment, and our `wait` sucks. Fix it by making processes stick around until their parent `wait`s for them, and then reap them.

# Userspace Projects

## Thread-local storage
Add support for thread-local storage to the toolchain.