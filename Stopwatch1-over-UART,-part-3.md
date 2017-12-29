[Stopwatch1 over UART](https://github.com/LDmicro/LDmicro/wiki/Stopwatch1-over-UART), part 1.  
![default](https://user-images.githubusercontent.com/13471441/33474948-33ae2770-d685-11e7-95db-5474398c967a.png)  
The examples use PIC17F877.

**Example 1.** LDmicro "Compile HEX->ASM". Debugging in Proteus.  

**a)**  
![default](https://user-images.githubusercontent.com/13471441/34431712-08497458-ec7a-11e7-8553-e237919201b7.png)  
The UART baud rate is too slow, there are omissions in the terminal output,  
YDisplayBusy is high level almost all the time.  
![default](https://user-images.githubusercontent.com/13471441/34431678-d9bcbbfe-ec79-11e7-8ffa-9a75d9ff577f.png)  

**b)**  
![default](https://user-images.githubusercontent.com/13471441/34432240-4291a064-ec7e-11e7-86c2-563e1fe64105.png)  
Omissions occur less often.  
YDisplayBusy is still high level almost all the time.  
![default](https://user-images.githubusercontent.com/13471441/34432208-0ac63fa0-ec7e-11e7-99d0-ce0b984b5866.png)  

![default](https://user-images.githubusercontent.com/13471441/34432276-958e1270-ec7e-11e7-9ebc-346d90ceec04.png)  
After increasing the UART baud rate, we have no data omission at transmit time.  
YPlcCycleDuty and YDisplayBusy has duty сycle near 50%.  
![default](https://user-images.githubusercontent.com/13471441/34432302-c70088a6-ec7e-11e7-9476-10bf00404f02.png)  
[SWATCH1_hex_asm_pic.ZIP](https://github.com/LDmicro/LDmicro/files/1592777/SWATCH1_hex_asm_pic.ZIP)  

**Example 2.** LDmicro "Compile HI-TECH C for PIC". Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33582705-261bafec-d95f-11e7-9d69-f0b1a8278f71.png)  
The Proteus screenshots are the same as in example 1, part b).  
[SWATCH1_AvrStudio.ZIP](https://github.com/LDmicro/LDmicro/files/1529188/SWATCH1_AvrStudio.ZIP)  

**Example 3.** LDmicro "Compile CodeVisionAVR C". Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33582369-9151ab4c-d95d-11e7-8cfa-da7168cd443b.png)  
The Proteus screenshots are the same as in example 1, part b).  
[SWATCH1_CvAvr.ZIP](https://github.com/LDmicro/LDmicro/files/1529187/SWATCH1_CvAvr.ZIP)  

Any questions to LDmicro.GitHub@gmail.com.  
