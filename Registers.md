# Registers

This system has 4 registers. They are labeled as A, B, X, and Y.  

## Loading into Registers

This system includes loading Immediate values, and values from memory.  

Loading values, both immediate, and non-immediate use the command LD(r), where r is a register's name. 
To discern between loading Immediate Values, and Values from Memory, use the following rules:  

1. Immediate values are always preceded by "**#**".
1. Memory values, which are not a label are preceded by "**$**"
1. Labels are not preceded by anything.

Here are some examples:
```
LDA #F0 ; This loads 0xF0 into register A.  

LDB $0300 ;This loads the value at 0x300 in memory into B. 

LDX Key ; This loads the value at label "Key" into X.
```

## Storing into Memory
Storing values in this system use the same rules as above. Those being:
1. Memory values, which are not a label are preceded by "**$**"
1. Labels are not preceded by anything.

Here are some examples:
```
STA $4000 ; This stores A into memory 0x4000
STB IOa   ; This stores B into the first bit of IO
```

This system also allows loading and storing at an index. To do this, follow these steps:
1. Load the index you wish to store at into X
1. Load the value you wish to store into any register
1. Use the ST(r), X command to store at an index of X.

Example:
```
LDX #40 ;Store into the 40th byte of indexed mem
LDA #50 ;Load A to be 0x50
STA, X  ;Store A at location X
```
