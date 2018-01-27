# How to launch qemu for arm
qemu-system-arm -M versatilepb -m 128M -nographic -s -S

other options:
-kernel boot.bin

if with -kenerl option, the emulator starts at 0x100000.
for start@0x0, use gdb to load the program and run

-serial 
