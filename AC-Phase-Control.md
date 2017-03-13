See [AC Phase Control](http://playground.arduino.cc/Main/ACPhaseControl)  
![ACwave](https://cloud.githubusercontent.com/assets/13471441/23837094/78677b56-078b-11e7-9c82-d3f2b4c1369e.png)  
T2 = will be constant determined by a minimum requirement of the traic.  
T3 = (1/60Hz)/2 = 8.3(3)ms constant is the "Zero crossing" signal.  

if T1 = 0ms сorresponds to 110 Vac  
if T1 = 8.3ms - 1ms - t2 = 7 ms  сorresponds to near 15-20 Vac  

Discretization of the time and quantization the voltage by level.  
![image1](https://cloud.githubusercontent.com/assets/13471441/23836976/5dd696fc-0789-11e7-9c84-095be95d0bcc.png)  
![image2](https://cloud.githubusercontent.com/assets/13471441/23836978/5dda7b14-0789-11e7-9339-75f552c996cc.png)  
The required acceleration (deceleration) time T0 is 1 second.  

Time discretization depend on "Zero crossing" signal. Nz = 1 s / 8.3(3) = 120.  
Required Step level is 0.1ms. PLC cycle time is equal to Step level = 0.1ms.  
Quantization by level depend on required Step level 0.1ms. Nl = 7ms / 0.1ms = 70.  
Actual number of quantization steps N = min(Nz, Nl) = 70.  

Multiplier K = round( T0 / (N * 8.3) ) = round( 1s / (70 * 8.3ms) ) = 2  
Actual acceleration (deceleration) time T0 is  
T0 = N * K * 8.3ms = 70 * 2 * 8.3ms = 1.16s  

**Version 1**  
![image](https://cloud.githubusercontent.com/assets/13471441/23775534/d8b3b0ee-0531-11e7-8d1f-b3a0c69fa0fa.png)  
Proteus
![image](https://cloud.githubusercontent.com/assets/13471441/23776386/af747e66-0536-11e7-9d2f-9448b2bfcc13.png)  

Start-Work-Stop  
[softstart1.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aG5tc05Yc01aeXM/view?usp=sharing)  
LD, hex, Proteus8.4 [SOFTSTART.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-WjNoU01TTndiQzQ/view?usp=sharing)  

**Note 1**  
There is **jitter** near 1 time PLC cycle since the external "Zero crossing" and  internal "PLC cycle" signals are not synchronous. Compliance with the condition **Duration of "Zero crossing" signal > "PLC cycle time"** is required  to detect "Zero crossing" signal in each PLC cycle.

[softstart2.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-akdQNXlqLXE1M1U/view?usp=sharing)  
![image](https://cloud.githubusercontent.com/assets/13471441/23835569/561bcb88-0772-11e7-9ff8-c3a94452dca5.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23835583/8b0e453c-0772-11e7-8925-a2df76ffa80e.png)  

**Note 2**  
The **problem** is very short PLC cycle = 0.1ms, duty of PLC cycle near 40%. Big LD program can't fit in 0.1ms.  
![softstart2](https://cloud.githubusercontent.com/assets/13471441/23789414/641156ea-0583-11e7-851d-248179a8eb2f.JPG)  

**Version 2**  
![image](https://cloud.githubusercontent.com/assets/13471441/23848473/1ec55884-07e0-11e7-9763-2c05ac9f11dc.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23848341/7d9fe172-07df-11e7-94e7-66edda4115cc.png)  
[softstart3.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-eEt0VDBETXJDMWs/view?usp=sharing)  
LD, asm, hex, Proteus8.4 [SOFTSTART2.ZIP](https://github.com/LDmicro/LDmicro/files/837950/SOFTSTART2.ZIP)  

If PLC cycle = 0.1ms is too short you can set:  
PLC cycle = 0.2ms, N = 35, K = 3, CK = 2  
PLC cycle = 0.3ms, N = 23, K = 5, CK = 4  
PLC cycle = 0.4ms, N = 17, K = 7, CK = 6  
PLC cycle = 0.5ms, N = 14, K = 9, CK = 8  

Any questions to LDmicro.GitHub@gmail.com.  
