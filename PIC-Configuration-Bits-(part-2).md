[See part 1](https://github.com/LDmicro/LDmicro/wiki/PIC-Configuration-Bits)  

**Example 3**  
Select PIC16F88 internal oscillator 8 MHz  
RA5 - Input pin.  
RA6, RA7 - Bidirectional I/O pin.  

![image](https://cloud.githubusercontent.com/assets/13471441/23795294/756c6230-059d-11e7-89b5-443576177763.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23850842/ce9c9f34-07e9-11e7-8d00-8c6bfe5304d5.png)  
**Note:** First PLC cycle will wrong, but next will right 1ms.  
![pic16f88intosc8mhz](https://cloud.githubusercontent.com/assets/13471441/23795466/8af39dac-059e-11e7-926f-0781c908ede8.JPG)  
[PIC16F88intOsc8MHz.ZIP](https://github.com/LDmicro/LDmicro/files/833917/PIC16F88intOsc8MHz.ZIP)  
**Q:** What is 0X72 in your example?  
![image](https://cloud.githubusercontent.com/assets/13471441/23850888/06e944d2-07ea-11e7-91d2-1fcdd54dc428.png)  

**Example 4**  
**Q:** [How to set internal oscillator frequency to 8MHz or 4 MHz or 32kHz for PIC16F886?](http://cq.cx/ladder-forum.pl?action=viewthread&parent=338&tt=1511689420) (by Mukesh Pandey) Sat Nov 25 2017  

LDmicro defines PIC16F886 configuration words in mcutable.h as **0x3EFF23E2**:  
(0x38 << (8+16)) | // Unimplemented: Read as 1  
(3 << (9+16)) | // flash write protection off  
(0 << (8+16)) | // BOR at 2.1 V  
(0xff << 16) |  // Unimplemented: Read as 1  
(1 << 13) |     // ICD disabled  
(0 << 12) |     // LVP disabled  
(0 << 11) |     // fail-safe clock monitor disabled  
(0 << 10) |     // internal/external switchover disabled  
(3 <<  8) |     // brown-out detect enabled  
(1 <<  7) |     // data code protection disabled  
(1 <<  6) |     // code protection disabled  
(1 <<  5) |     // nMCLR enabled  
(0 <<  4) |     // PWRTE enabled  
(0 <<  3) |     // WDTE disabled  
(2 <<  0),      // HS oscillator  
![default](https://user-images.githubusercontent.com/13471441/33258013-eae1f2b4-d360-11e7-8920-72272b3b28b6.png)  
![default](https://user-images.githubusercontent.com/13471441/33259639-2e5f8114-d366-11e7-8be1-146803344d72.png)  

**First**, you need to change "FOSC: Oscillator Selactin bits" to "INTOSCIO oscillator: I/O function on RA6,  I/O function on RA7"  
![default](https://user-images.githubusercontent.com/13471441/33259737-81eb19a6-d366-11e7-8e1e-ec862e3eb471.png)  
and set configuration words to **0x3EFF23E4**  
![default](https://user-images.githubusercontent.com/13471441/33260306-176ef53c-d368-11e7-8af0-63ba38abdb0d.png)  

After compile LD file you get default internal oscillator frequency **4 MHz**  
![default](https://user-images.githubusercontent.com/13471441/33261506-a42dfcf4-d36b-11e7-8a96-b9affb88d7c3.png)  

**Second**, to set internal oscillator frequency to **32 kHz** you need to change OSCCON: OSCILLATOR CONTROL REGISTER
to 0x08  
![default](https://user-images.githubusercontent.com/13471441/33263160-73938b8a-d371-11e7-9910-24eab97cd1b6.png)  

To set internal oscillator frequency to **8 MHz** you need to change OSCCON: OSCILLATOR CONTROL REGISTER
to 0x78  
![default](https://user-images.githubusercontent.com/13471441/33263497-c593d4de-d372-11e7-9549-b4fdf410d8f1.png)  

[PIC Configuration Bits (part 3)](https://github.com/LDmicro/LDmicro/wiki/PIC-Configuration-Bits-(part-3))  

Any questions to LDmicro.GitHub@gmail.com  
