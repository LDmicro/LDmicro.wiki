This page caused by [LDmicro Forum - Disable Pull-up resistor](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7164&tt=1523302363)  
See also [Pull up resistors](https://github.com/LDmicro/LDmicro/wiki/Pull-up-resistors)  

* **8-bit Atmel Microcontrollers**  
MCUCR – MCU Control Register.  
Bit – PUD: Pull-up Disable.  
When this bit is written to one, the I/O ports pull-up resistors are disabled even if the DDxn and PORTxn Registers
are configured to enable the pull-up resistor ({DDxn, PORTxn} = 0b01).  
**MCUCR address is 0x55.** See datasheet for detail.  
PUD bit differs for various MCU's:  

**PUD bit is 4** for ATmega1281, ATmega1284P, ATmega164P, ATmega168, ATmega16U4, ATmega2560, ATmega2561, ATmega324P, ATmega324PA, ATmega328P, ATmega32U4, ATmega48, ATmega640, ATmega644, ATmega88, etc.  
![image](https://user-images.githubusercontent.com/13471441/40913152-5be8c516-67fc-11e8-9e3c-5a73073b116b.png)  

**PUD bit is 2** for ATmega128, ATmega16, ATmega162, ATmega32, ATmega64, ATmega8, ATmega8515, etc.  

**PUD bit is 6** for ATtiny85, etc.  

* **8-bit PIC Microcontrollers**  
