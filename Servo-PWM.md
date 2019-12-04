Discussion 1: [SG90](http://cq.cx/ladder-forum.pl?action=viewthread&parent=6854&tt=1516552395)  
Discussion 2: [Can't set pwm](http://cq.cx/ladder-forum.pl?action=viewthread&parent=3)  
[SG90.pdf](https://github.com/LDmicro/LDmicro/files/1650082/SG90.pdf)    
![default](https://user-images.githubusercontent.com/13471441/35199144-cc058c2a-ff02-11e7-86be-0c1164e506b3.png)  
The SG90 servo requires a time-based pulse with a period of 20 ms (50 Hz) and  
the workspace is from 1 ms (-90 degrees) to 2 ms (+90 degrees).  
There are two complexity:  
* PWM frequency. It may be too slow.  
* PWM resolution. Workspace is 2 ms - 1 ms = 1 ms. The short workspace reduces PWM resolution at 20 times (20 ms / 1 ms).  

**1. AVR**  
* The AVR MCU can generate only a few PWM frequencies depending on Fclk, the selected resolution (TOP+1) and the prescaler.  
![default](https://user-images.githubusercontent.com/13471441/35198917-c0ec214a-fefe-11e7-96df-3d2fdd857d64.png)  
LDmicro will choose the closest achievable frequency; if the error is large (>5%) then it will warn you.  
You can calculate or mesure the actual PWM frequency or set the knowingly small (large) PWM frequency to get a warning message with achievable frequencies.  
Thus, we can accept a PWM frequency of **61 Hz** or  
we can use an external generator of 50x1024x256=**13107200 Hz** instead of 16 MHz and  
get hard **50 Hz** PWM frequency.  

* Depending on the timer resolution (8 or 16 bits), the PWM will have 8 bit or 8/9/10 bit resolution.  
Timers 0 and 2 are usually 8 bit.  
Timers 1,3,4,5 are usually 16 bit.  
Use PWM based on timers 1,3,4 or 5 to give a high resolution.  

![default](https://user-images.githubusercontent.com/13471441/35199266-909013ac-ff04-11e7-830f-0f8329833f0e.png)  
Use 10-bit PWM resolution to get  
61 Hz PWM frequency with  
62 motion steps from -90 to 90 degrees  
with 2,88 degrees per step.  

![default](https://user-images.githubusercontent.com/13471441/35199738-0cae3a12-ff0b-11e7-8025-51abf3f3a0ab.png)  
-90 degrees, 1 ms, duty 61  
![default](https://user-images.githubusercontent.com/13471441/35199779-9b0585b8-ff0b-11e7-8a65-d904a87fdcda.png)  
+90 degrees, 2 ms, duty 124  
![default](https://user-images.githubusercontent.com/13471441/35199788-e22c4cec-ff0b-11e7-9d46-2ec2e2c52557.png)  
0 degrees, 1.5 ms, duty 93  
![default](https://user-images.githubusercontent.com/13471441/35199828-6b7afcaa-ff0c-11e7-8bf8-5a7606219a29.png)  

LDmicro v4.3.6 tested in Proteus.  
[servo pwm.zip](https://github.com/LDmicro/LDmicro/files/1650317/servo.pwm.zip)  

**2. PIC**  
To get a PWM frequency of 50 Hz, you must set the MCU crystal frequency less than 819 kHz.  
![default](https://user-images.githubusercontent.com/13471441/35228166-b5c208d0-ff98-11e7-939d-f4b6fca800b2.png)  
0 degrees, 1.5 ms, duty 38  
![default](https://user-images.githubusercontent.com/13471441/35224085-7b06771e-ff8c-11e7-9287-6bc5f0ea9bbb.png)  
[servo pwm PIC16F887.zip](https://github.com/LDmicro/LDmicro/files/1652525/servo.pwm.PIC16F887.zip)  

Any questions to LDmicro.GitHub@gmail.com  
Best regards.  
Ihor Nehrutsa.  
