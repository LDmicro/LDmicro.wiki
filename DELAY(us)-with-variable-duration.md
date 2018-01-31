[Constant DELAY(μs)](https://github.com/LDmicro/LDmicro/wiki/DELAY-us)  
In LDmicro v4.3.7, a **DELAY(μs)** operation with **variable** duration was implemented.  
To convert the time interval to the internal representation of the variable DELAY() uses the TIME2DELAY() operation.  
![default](https://user-images.githubusercontent.com/13471441/35597183-e5640a0a-0625-11e8-9f9f-52584475b57c.png)  

**Note:**  
 * DELAY() does not use any hardware timers/counters, only the "empty" software loop and the NOP operation are used.  
 * Not all times are achievable. The DELAY() resolution can exceed 1 μs.  
 * "Long" time intervals are possible, but in practice, the more correct solution will be the uses of the TON, TOF, THI, TLO, etc. timers.
![default](https://user-images.githubusercontent.com/13471441/35598379-c3da06fe-062b-11e8-8033-5ee74ff39ae8.png)  

10μs delay.  
![default](https://user-images.githubusercontent.com/13471441/35597914-454f5ade-0629-11e8-96b9-4f4265b33b90.png)  

100μs delay.  
![default](https://user-images.githubusercontent.com/13471441/35598260-fe1068e6-062a-11e8-98cd-6933d0deed02.png)  

1ms delay.  
![default](https://user-images.githubusercontent.com/13471441/35598169-64e14320-062a-11e8-98a3-53392898bfd8.png)  

LD, hex, asm, Proteus [DELAY_PIC877.ZIP](https://github.com/LDmicro/LDmicro/files/1679960/DELAY_PIC877.ZIP)  
 
Any questions to LDmicro.GitHub@gmail.com  
