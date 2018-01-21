Discussion 1: [SG90](http://cq.cx/ladder-forum.pl?action=viewthread&parent=6854&tt=1516552395)  
Discussion 2: [Can't set pwm](http://cq.cx/ladder-forum.pl?action=viewthread&parent=3)  
[SG90.pdf](https://github.com/LDmicro/LDmicro/files/1650082/SG90.pdf)    

The SG90 servo requires a time-based pulse with a period of 20 ms (50 Hz) and  
the workspace is from 1 ms (-90 degrees) to 2 ms (+90 degrees).  
There are two complexity:  
* PWM frequency. It may be too slow.  
* PWM resolution. Workspace is 2 ms - 1 ms = 1 ms. The short workspace reduces PWM resolution at 20 times (20 ms / 1 ms).  

**1. AVR**  



Depending on the timer resolution (8 or 16 bits), the PWM will have 8 bit or 8/9/10 bit resolution.  
Timers 0 and 2 are usually 8 bit.  
Timers 1,3,4,5 are usually 16 bit.  
Use PWM based on timers 1,3,4 or 5 to give a high resolution.  


**2. PIC**  
