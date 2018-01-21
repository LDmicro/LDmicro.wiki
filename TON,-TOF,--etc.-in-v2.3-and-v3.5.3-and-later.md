**1) v2.3**  
**Attention!** TON, TOF, RTO timers in LDmicro v2.3 are **shorter** than those specified in the LD file. They **shorter** at one PLC cycle time.

**TON**  
![default](https://user-images.githubusercontent.com/13471441/31821390-a5541e32-b5ad-11e7-8b16-5af2ed48388f.png)  
TON, TOF timers in LDmicro v2.3 are shorter than those specified in the LD file.  
**1 ms** instead **2 ms**  in LDmicro v2.3 !!!  
![ton_x3_v23](https://user-images.githubusercontent.com/13471441/31823130-b9cfc2e8-b5b3-11e7-911a-2bf12ee24a80.JPG)  

**Disadvantages:**  
* Timers are shorter than expected. When the timer delay time is set to 2 * PLC cycle time, then the actual timer delay is 1 * PLC cycle time, and the deviation is 50%.  
![default](https://user-images.githubusercontent.com/13471441/35152606-b09e897e-fd2b-11e7-937d-7bd9b422e637.png)  
* It is not possible to set a timer delay equal to the PLC cycle time.  

**Advantages:**
* In some special rungs, it becomes the user-friendly effect.  
![default](https://user-images.githubusercontent.com/13471441/35153113-d51af402-fd2d-11e7-9787-bff191306acd.png)  


***
**2) v3.5.3**

**TON**  
**2 ms** TON as expected in LDmicro v3.5.3 !!!  
![ton_x3_v353](https://user-images.githubusercontent.com/13471441/31823256-32b2e3ac-b5b4-11e7-9871-f0699dc73425.JPG)  

**TOF**  
![default](https://user-images.githubusercontent.com/13471441/31841240-448a2aa8-b5f1-11e7-8171-f0840c63a475.png)  
**2 ms** TOF as expected in LDmicro v3.5.3 !!!  
![default](https://user-images.githubusercontent.com/13471441/31828289-7b309d14-b5c2-11e7-8a0d-a8c0f0791086.png)  

**RTO**  
![default](https://user-images.githubusercontent.com/13471441/31840991-4aa44082-b5f0-11e7-805f-28aa23299fdb.png)  
**2 ms** RTO as expected in LDmicro v3.5.3 !!!  
![default](https://user-images.githubusercontent.com/13471441/31842255-e68bb688-b5f5-11e7-8b05-7c35ea4eaa51.png)  

LD, Proteus, pictures in [x3.zip](https://github.com/LDmicro/LDmicro/files/1403426/x3.zip). Try to simulate.  

**v3.5.3 PRO**  
* When we make delays based on TON, TOF, RTO and when delays follow one after another (sequential on or off) (sequential rising or falling), we get the correct time delays. See the sequences Y0->Y1-Y2 on upper picture.  

**v3.5.3 CONTRA**  
* When we use TON, TOF, RTO to generate cyclic signals and use sefl-reset we should take into consideration sefl-reset cycle.

**RTO**  
![default](https://user-images.githubusercontent.com/13471441/31826085-c71ebcfc-b5bc-11e7-966f-e4f70e236112.png)  
Y0 period T = RTO 4ms + PLC cycle time 1ms = 4ms + 1ms= 5ms,  
Y1 frequency F = 1 / T = 1 / 5 ms = 200 Hz  
![default](https://user-images.githubusercontent.com/13471441/31826765-9bfb42fa-b5be-11e7-9037-e7420c3273ff.png)  

**TON**  
![ton_cycle_ld](https://user-images.githubusercontent.com/13471441/31846347-2c6d8e52-b613-11e7-8f27-3a621039d024.JPG)  
![ton_cycle_v353](https://user-images.githubusercontent.com/13471441/31846346-2c4ba15c-b613-11e7-900d-170b7f78c60b.JPG)  
Y0 - output of the T0 TON 4 ms timer  
Y1 - the moment of time where output of TON timer rising  
Y_0 - is inverse to Y0 (wiil be inverted in next PLC cycle) and is shifted by one PLC cycle time  
Y_0 - input of the T0 TON 4 ms timer  
Y2 - shows the ticks of the TON timer  

**3) v4.3.6**  
Timer delay calculated as in v3.5.3 and  
you can adjust the delay.  
Total timer delay (ms) = Delay (ms) + Adjust * PLC cycle time (ms).  
![default](https://user-images.githubusercontent.com/13471441/35154619-8689545e-fd33-11e7-97ef-477fd1fb843e.png)  
When LDmicro open LD files marked inside as LDmicro0.1, then adjust -1 is applied as in v2.3.  

**Advantages:**  
* More user-friendly in some cases.  
* More backward compatibility.  

Please give more special cases with timers to LDmicro.GitHub@gmail.com  
