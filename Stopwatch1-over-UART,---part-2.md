[Stopwatch1 over UART](https://github.com/LDmicro/LDmicro/wiki/Stopwatch1-over-UART), part 1.  
![default](https://user-images.githubusercontent.com/13471441/33474948-33ae2770-d685-11e7-95db-5474398c967a.png)  

**Example 1.** LDmicro "Compile HEX->ASM". Debugging in Proteus.  

**a)**  
![default](https://user-images.githubusercontent.com/13471441/33477575-d2459aa4-d68e-11e7-8ea2-b277db594508.png)  
The UART baud rate is too slow, there are omissions in the terminal output,  
YDisplayBusy is high level almost all the time.  
![default](https://user-images.githubusercontent.com/13471441/33477545-af993f7e-d68e-11e7-9328-7bb6a4c015a1.png)  

**b)**  
![default](https://user-images.githubusercontent.com/13471441/33478159-06762530-d691-11e7-99d0-729ab93297e3.png)  
After increasing the UART baud rate and speeding up the PLC cycle time, we get only  one omission at initialisation time.  
YPlcCycleDuty and YDisplayBusy has duty сycle near 50%.  
![default](https://user-images.githubusercontent.com/13471441/33478114-dc1509d2-d690-11e7-95b8-14e9240569d9.png)  
![default](https://user-images.githubusercontent.com/13471441/33478298-7d8ea372-d691-11e7-8fd3-e86d67f4d58a.png)  
![default](https://user-images.githubusercontent.com/13471441/33478327-980eed38-d691-11e7-91de-6188e3ed92f8.png)  
[SWATCH1_hex_asm.ZIP](https://github.com/LDmicro/LDmicro/files/1521540/SWATCH1_hex_asm.ZIP)  

**Example 2.** LDmicro "Compile Sketch for ARDUINO". Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33481113-c4217b7a-d69b-11e7-835b-b8d1eb627bc7.png)  

**a)**  
![default](https://user-images.githubusercontent.com/13471441/33481412-04dff78a-d69d-11e7-8c31-af56c6ba437c.png)  
The UART transmission is too slow.  
YPlcCycleDuty has a duty сycle of more than 100%. Some PLC cycle times is longer than expected !!!  
![default](https://user-images.githubusercontent.com/13471441/33481535-a1d9f91e-d69d-11e7-9a5e-d495f21e2978.png)  
Serial.flush () was used instead of simply return the Ready / Busy flag.  
![default](https://user-images.githubusercontent.com/13471441/33481670-39c0299c-d69e-11e7-8c00-f1220ce204c3.png)  

**b)**  
![default](https://user-images.githubusercontent.com/13471441/33481348-c4d2cb36-d69c-11e7-9758-90b440ed02a1.png)  
Not ideal PLC cycle timing.  
![default](https://user-images.githubusercontent.com/13471441/33481546-b1e2269c-d69d-11e7-8041-c605ab82ff0e.png)  
Where is the overhead in IsPlcInterval()?  
![default](https://user-images.githubusercontent.com/13471441/33481518-8b7316f6-d69d-11e7-8262-3781f74f6f5b.png)  
[SWATCH1_arduino.ZIP](https://github.com/LDmicro/LDmicro/files/1521541/SWATCH1_arduino.ZIP)  

**Example 3.** LDmicro "Compile AVR-GCC, Atmel AVR Toolchain, WinAVR C". Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33582705-261bafec-d95f-11e7-9d69-f0b1a8278f71.png)  
The Proteus screenshots are the same as in example 1, part b).  
[SWATCH1_AvrStudio.ZIP](https://github.com/LDmicro/LDmicro/files/1529188/SWATCH1_AvrStudio.ZIP)  

**Example 4.** LDmicro "Compile CodeVisionAVR C". Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33582369-9151ab4c-d95d-11e7-8cfa-da7168cd443b.png)  
The Proteus screenshots are the same as in example 1, part b).  
[SWATCH1_CvAvr.ZIP](https://github.com/LDmicro/LDmicro/files/1529187/SWATCH1_CvAvr.ZIP)  

Any questions to LDmicro.GitHub@gmail.com.  
