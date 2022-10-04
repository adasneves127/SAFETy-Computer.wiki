# Hardware Basics

Schematics for this project are made in KiCad, and will be able to be found in the "Schematics" folder

The sheets found within the schematics are as follows:
* [Registers](https://github.com/adasneves127/SAFETy-Computing/wiki/Registers)
* [IO](https://github.com/adasneves127/SAFETy-Computing/wiki/IO)
* [Memory](https://github.com/adasneves127/SAFETy-Computing/wiki/Memory)
* IR/SP/PC (Ins. Reg, Stack Pointer, Prog. Counter)
* ALU
* Datapath Controller
* Control Unit


The information on these sheets can be found on their respective pages.

# Hardware Overview:

This system is designed using all 7400 series chips (Except where not feasible, such as Memory.  
The main sub-family of these chips are the 74LS group, with the only exception being the 74HCT for the video card.

## Memory Overview:
This system can access up to 2 GiB of memory, with 32 KiB being RAM, and the rest being ROM. However, the system can only access up to 64K at a time, with the ROM being 64 KiB pages of 32 KiB.  
The banks are switched by writing to memory addresses $7FFE and $7FFF (Last 2 bytes of RAM).  
The ROM from this system is comprised of a Compact Flash card, however, no matter how large a card you use, the system is limited to 2 GiB.  

## Register Overview:
This System has 4 registers, labeled A, B, X, and Y. All Arithmetic operations are available to all 4 registers.  
Using the X register, we can load and store at an index in memory. This index is restricted to the last 256 bytes of the current memory page.

## Video Overview:
This system outputs a 640x480 VGA signal.  
The memory from the video is shared with the main system memory, using a dual port, asynchronous RAM chip, allowing both the video card and the system to read or write to video memory at the same time.

## IO Overview:
This system has 8 IO bytes, and a DDR Byte.  
More on this will be covered in the IO page.



