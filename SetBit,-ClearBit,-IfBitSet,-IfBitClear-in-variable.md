SetBit, ClearBit, IfBitSet, IfBitClear in variable works with bit number(bit position).  
Bit # 0 is LSB.  

Bit # - Binary mask - Hexadecimal mask:  
0 ----- 0b00000001 - 0x01  
1 ----- 0b00000010 - 0x02  
2 ----- 0b00000100 - 0x04  
3 ----- 0b00001000 - 0x08  
4 ----- 0b00010000 - 0x10  
5 ----- 0b00100000 - 0x20  
6 ----- 0b01000000 - 0x40  
7 ----- 0b10000000 - 0x80  
etc.

![default](https://user-images.githubusercontent.com/13471441/35619355-709f0d44-0686-11e8-93f4-99b6c0b27080.png)  
![default](https://user-images.githubusercontent.com/13471441/35619273-26b10d5e-0686-11e8-91e8-6c057cfc3c8a.png)  

[SetBit.zip](https://github.com/LDmicro/LDmicro/files/1681449/SetBit.zip)  
[SetBit_PIC877.zip](https://github.com/LDmicro/LDmicro/files/1681488/SetBit_PIC877.zip)  

**Updated**  
![default](https://user-images.githubusercontent.com/13471441/35968017-562505cc-0ccb-11e8-87ea-ec5624b17de2.png)  
var must be a variable, not a literal value.  
The size of var must be from 1 to 4 bytes.  
bit can be a literal number or a variable.  
bit can have a value of:  
0-7 if sizeof(var) == 1 byte,  
0-15 if sizeof(var) == 2 bytes,  
0-23 if sizeof(var) == 3 bytes,  
0-31 if sizeof(var) == 4 bytes.  
![default](https://user-images.githubusercontent.com/13471441/35968334-316425c8-0ccc-11e8-91bf-b56fc3884a3a.png)  

[SetBit_PIC877_ATmega2560.zip](https://github.com/LDmicro/LDmicro/files/1706597/SetBit_PIC877_ATmega2560.zip)  

Any questions to LDmicro.GitHub@gmail.com
