[AC Phase Control](http://playground.arduino.cc/Main/ACPhaseControl)  
![ACwave](https://cloud.githubusercontent.com/assets/13471441/23775297/aa630434-0530-11e7-9735-b38e29fc8ae1.png)  
t2 = will be constant determined by a minimum requirement of the traic.  
t3 = (1/60Hz)/2 = 8.33333333333333 ms  
So  
if t1 = 8.3ms - 1ms - t2 = 7 ms  сorresponds to near 15-20 Vac  
if t1 = 0ms сorresponds to 110 Vac  
t1(max) = 0.1ms * 70 = 7 ms  
![image](https://cloud.githubusercontent.com/assets/13471441/23775534/d8b3b0ee-0531-11e7-8d1f-b3a0c69fa0fa.png)  
Proteus
![image](https://cloud.githubusercontent.com/assets/13471441/23776386/af747e66-0536-11e7-9d2f-9448b2bfcc13.png)  

Start-Work-Stop  
[softstart1.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aG5tc05Yc01aeXM/view?usp=sharing)  

![image](https://cloud.githubusercontent.com/assets/13471441/23790930/ca21ebe2-0589-11e7-9b45-46f353c56473.png)  
Acceleration (deceleration) time T0 = 70 * 8.3ms = 581ms  

There is jitter ~1ms since the numbers are not multiple 10kHz/60Hz=166.(6)  
[softstart2.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-akdQNXlqLXE1M1U/view?usp=sharing)  

The **problem** is very short PLC cycle = 0.1ms, duty of PLC cycle near 40%. Big LD program can't fit in 0.1ms.  
![softstart2](https://cloud.githubusercontent.com/assets/13471441/23789414/641156ea-0583-11e7-851d-248179a8eb2f.JPG)  

LD, hex, Proteus8.4 [SOFTSTART.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-WjNoU01TTndiQzQ/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com.  