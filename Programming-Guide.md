# Programming Guide
This is a quick guide on how to program this computer.  
This system uses an assembly language similar to the MOS 6502 CPU.  
The full instruction set can be found here: [DML Instruction Set.xlsx](https://github.com/adasneves127/SAFETy-Computing/blob/master/Hardware/DML%20Instruction%20Set.xlsx)

## File Types
This repository has all code assembly in .SAF or .SAFTEH files.

### SAF Files
SAF are user-created full programs

### SAFH files
SAFH files are the equivalent of C/C++ "Header" files, where they contain extra code, allowing easy re-use of portions of code.  
Examples of SAFH files:  
* LCD.SAFH -- Adds support for the LCD display functions, such as:
  * Initialize -- Initializes the screen with Cols A, and Rows B
  * Clear  -- Clears the display
  * Config -- Allows the user to set the bits of A to configure the display.
  * WriteOne -- Writes one character to the display
  * WriteBlock -- Writes from indexed mem X, to stop index Y to the display.


## Flashing Program (WIP)
To flash your program to the system, use the Arduino Mega script provided in this repository.
Once you upload the Arduino script to the Mega, insert your CF card, and then run the python file `comWrapper.py <ScriptFile>. 
After this script is run, it will transmit the data from your computer, to the arduino, which will flash it to the CF card.  
Once the script is done, you can insert the CF card back into the computer, and run your program.

## Reserved Keywords
|  Name  | Location | Purpose |
| ------ | -------- | ------- |
| IOa    | $7FF0    | First bit of IO Space, and Keyboard Input |
|Keyboard|  $7FF0   | First bit of IO Space, and Keyboard Input |
| IOb    | $7FF1    | Second bit of IO Space, and LCD Display   |
| IOc    | $7FF1    | Third bit of IO Space, and LCD Display   |
| IOd    | $7FF1    | Fourth bit of IO Space, and LCD Display   |
| IOe    | $7FF1    | Fifth bit of IO Space, and LCD Display   |
| IOf    | $7FF1    | Sixth bit of IO Space, and LCD Display   |
| IOg    | $7FF1    | Seventh bit of IO Space, and LCD Display   |
| IOh    | $7FF1    | Eighth bit of IO Space, and LCD Display   |
| DDR    | $7FF1    | IO Data Direction Byte   |
| VIDLO  | $2000  | Low Address Video Memory|
| VIDHI  | $4FFF  | High Address Video Memory|
| VIDMODE| $4FFF  | Video Settings (Upper: Typeface, Lower: Text Color)|

## Character ROMS
This system has a user-definable Character Rom.  
The ROM has enough space for 16 typefaces.  

The first 2 typefaces must remain in the same order.  
1. UTF-8 Standard 
1. Basic Graphic Symbols

Typefaces 3 - 16 are fully up to the user to define.
Font faces can be changed by writing to 
