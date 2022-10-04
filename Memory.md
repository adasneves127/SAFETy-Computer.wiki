# Memory
This system has 2 GiB of total memory space.  
However, while it has 2 GiB of address space, it only uses 16 bit addresses.  

## RAM
This system has 32K of RAM. The RAM space goes from $0000 to $7FFF. RAM is shared with the video card, however, we are using a Renesas 7007 Dual port Asynchronous Static Ram chip.  
By using this chip, the datapath has a seperate Address, Data, and Instruction bus from the video card.  
The following are key locations in memory:  

$7FF0 - $7FF7: I/O Bytes 0-7:  
* $7FF0 - Keyboard / I/Oa  
* $7FF1 - LCD Display / I/Ob 
* $7FF2 - I/Oc  
* $7FF3 - I/Od  
* $7FF4 - I/Oe  
* $7FF5 - I/Of  
* $7FF6 - I/Og  
* $7FF7 - I/Oh  
* $7FF8 - I/O DDR  

$7FFE - $7FFF:
* Banked RAM selector

## ROM
This system is able to access up to 2 G of memory.  
For storing ROM, this system utilizes a compact flash card, which allows the quick changing of program data.

For uploading programs to the computer, use the included Arduino program, and the program "Python Com Wrapper" to flash your program.
