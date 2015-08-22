This page describes the syntax needed for accessing addressable memory from scripts and memory tables.

Syntax: **A,Tnnn[.b][:ss][,mm]**

| Prefix | Description |
| --- | --- |
| **A** | memory area as defined by user |
| **T** | data type see list of supported data types |
| **nnn** | byte offset |
| **b** | bit number |
| **ss** | size (for strings) |
| **mm** | number of elements (arrays used if mm > 1) |

Examples:
* DB100,X100.2
* M,DI55
* DB50,C20:20
* I,B0,5

Supported data types:

| Data type | Name | Description |
| --- | --- | --- |
| **B** | byte | 8 bit unsigned |
| **I** | int | 16 bit signed |
| **W** | word | 16 bit unsigned |
| **DW** | dword | 32 bit unsigned |
| **DI** | dint | 32 bit signed |
| **REAL** | real | 32 bit floating point |
| **C** | character | 8 bit |
| **STRING** | S7STRING | (not yet supported) header with 1 byte total length + 1 byte actual length |
| **DT** | S7_DATE_AND_TIME | 8 byte (Variable table format local ISO: 2015-07-21T21:20:50.250) |
| **X** | bit | boolean true/false 0/1 also supported |
