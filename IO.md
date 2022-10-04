# IO

This system supports 8 Bytes of IO, as well as a DDR byte.

These bytes are located at Mem $7FF0 - $7FF7, with the DDR byte being stored at $7FF8.

## Byte Organization:
These bytes are organized as follows:  
0. Keyboard
>* Has labels Keyboard and IOa
1. LCD Display
>* Has Labels LCD and IOb
2-7:
>* Has labels IOc - IOh

The DDR (Data Direction Register) is used to show if we are reading or writing to that address.
Attempting to perform the opposite operation to what is selected will fail.  
Each I/O bit has an RJ45 connector used for connections between external circuits and the computer.  
The lights on each port is used to display the status of each port.  
An orange light on the RJ45 port means "Input", and a green light means "Output"

**More Information will be added here as it comes into design**