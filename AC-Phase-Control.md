See [AC Phase Control](http://playground.arduino.cc/Main/ACPhaseControl)  
**Input, gate, output voltage for one period of signals.**  
![ACwave](https://cloud.githubusercontent.com/assets/13471441/23837094/78677b56-078b-11e7-9c82-d3f2b4c1369e.png)  
T2 = will be constant determined by a minimum requirement of the traic.  
T3 = (1/60Hz)/2 = 8.3(3)ms constant is the "Zero crossing" signal.  

T1 = 0ms(100%) сorresponds to 110 Vac  
T1 = 1 ms сorresponds to 105.9 Vac  
T1 = 2 ms сorresponds to 94.6 Vac  
T1 = 3 ms сorresponds to 77.8 Vac  
T1 = 4 ms сorresponds to 57.8 Vac  
T1 = 4.2ms(50%) сorresponds to 55 Vac  
T1 = 5 ms сorresponds to 37.3 Vac  
T1 = 6 ms сorresponds to 19.4 Vac  
T1 = 7 ms сorresponds to 6.5 Vac  
![softstart110vac](https://cloud.githubusercontent.com/assets/13471441/23901455/fe413cf4-08c5-11e7-9545-19c9b6067bb0.PNG)  
T1 = 2.05ms(75%) сorresponds to 93.9 Vac  
![softstart110vac_75](https://cloud.githubusercontent.com/assets/13471441/23901454/fe1f1d72-08c5-11e7-8968-b1aa2dfde6b0.PNG)  
T1 = 6.22(25%) сorresponds to 16.1 Vac  
![softstart110vac_25](https://cloud.githubusercontent.com/assets/13471441/23901456/fe500d2e-08c5-11e7-974f-13950d061906.PNG)  

**Discretization of the time and quantization the voltage by level.**  
![image1](https://cloud.githubusercontent.com/assets/13471441/23836976/5dd696fc-0789-11e7-9c84-095be95d0bcc.png)  
![image2](https://cloud.githubusercontent.com/assets/13471441/23836978/5dda7b14-0789-11e7-9339-75f552c996cc.png)  
The required acceleration (deceleration) time T0 is 1 second.  

Time discretization depend on "Zero crossing" signal. Nz = 1 s / 8.3(3) = 120.  
Required Step level is 0.1ms. PLC cycle time is equal to Step level = 0.1ms.  
Required quantization time is 7ms and less than 8.3ms "Zero crossing" signal.  
Quantization by level depend on required Step level 0.1ms. Nl = 7ms / 0.1ms = 70.  
Actual number of quantization steps N = min(Nz, Nl) = min(120, 70) = 70.  

Multiplier K = round( T0 / (N * 8.3) ) = round( 1s / (70 * 8.3ms) ) = 2  
Actual acceleration (deceleration) time T0 is  
T0 = N * K * 8.3ms = 70 * 2 * 8.3ms = 1.16s  

**Version 1**  
![image](https://cloud.githubusercontent.com/assets/13471441/23775534/d8b3b0ee-0531-11e7-8d1f-b3a0c69fa0fa.png)  
Proteus
![image](https://cloud.githubusercontent.com/assets/13471441/23776386/af747e66-0536-11e7-9d2f-9448b2bfcc13.png)  

Start Btn->Acceleration->Work->Stop Btn->Deceleration->OFF [softstart1.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aG5tc05Yc01aeXM/view?usp=sharing)  
LD, hex, Proteus8.4 in [SOFTSTART.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-WjNoU01TTndiQzQ/view?usp=sharing)  

**Note 1**  
There is **jitter** near 1 time PLC cycle since the external "Zero crossing" and  internal "PLC cycle" signals are not synchronous. Compliance with the condition **Duration of "Zero crossing" signal > "PLC cycle time"** is required  to detect "Zero crossing" signal in each PLC cycle.

"Jitter" [softstart2.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-akdQNXlqLXE1M1U/view?usp=sharing)  
![image](https://cloud.githubusercontent.com/assets/13471441/23835569/561bcb88-0772-11e7-9ff8-c3a94452dca5.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23835583/8b0e453c-0772-11e7-8925-a2df76ffa80e.png)  

**Note 2**  
The **problem** is very short PLC cycle = 0.1ms, duty of PLC cycle near 40%. Big LD program can't fit in 0.1ms.  
![softstart2](https://cloud.githubusercontent.com/assets/13471441/23789414/641156ea-0583-11e7-851d-248179a8eb2f.JPG)  

**Version 2**  
![image](https://cloud.githubusercontent.com/assets/13471441/23848473/1ec55884-07e0-11e7-9763-2c05ac9f11dc.png)  
You can change N from 70 down to 49 without any other changes in softstart.ld to adjust the minimum speed after deceleration.  
T1 = 5 ms сorresponds to 37.3 Vac  (N = 50)  
T1 = 6 ms сorresponds to 19.4 Vac  (N = 60)  
T1 = 7 ms сorresponds to 6.5 Vac (N = 70)  
![image](https://cloud.githubusercontent.com/assets/13471441/23848341/7d9fe172-07df-11e7-94e7-66edda4115cc.png)  
Start Btn->Acceleration->Work->Deceleration Limit->Deceleration->Low voltage work->Stop Limit->OFF [softstart3.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-eEt0VDBETXJDMWs/view?usp=sharing)  
LD, asm, hex, Proteus8.4 in [SOFTSTART2.ZIP](https://github.com/LDmicro/LDmicro/files/837950/SOFTSTART2.ZIP)  

If PLC cycle = 0.1ms is too short you can set:  
PLC cycle = 0.2ms, N = 35, K = 3, CK = 2  
PLC cycle = 0.3ms, N = 23, K = 5, CK = 4  
PLC cycle = 0.4ms, N = 17, K = 7, CK = 6  
PLC cycle = 0.5ms, N = 14, K = 9, CK = 8  

You can increase acceleration (deceleration) time T0 by increase CK multiplier.  

Any questions to LDmicro.GitHub@gmail.com.  