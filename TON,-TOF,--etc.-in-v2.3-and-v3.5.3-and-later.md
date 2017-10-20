**Attention!** TON, TOF, RTO timers in LDmicro v2.3 are **shorter** than those specified in the LD file. They **shorter** at one PLC cycle time.

[ton_x3.txt](https://github.com/LDmicro/LDmicro/files/1401931/ton_x3.txt)  
![default](https://user-images.githubusercontent.com/13471441/31821390-a5541e32-b5ad-11e7-8b16-5af2ed48388f.png)  
TON, TOF timers in LDmicro v2.3 are shorter than those specified in the LD file.  
**1 ms** instead **2 ms**  in LDmicro v2.3 !!!  
![ton_x3_v23](https://user-images.githubusercontent.com/13471441/31823130-b9cfc2e8-b5b3-11e7-911a-2bf12ee24a80.JPG)  
**2 ms** as expected in LDmicro v3.5.3 !!!  
![ton_x3_v353](https://user-images.githubusercontent.com/13471441/31823256-32b2e3ac-b5b4-11e7-9871-f0699dc73425.JPG)  

**v3.5.3 PRO**  
When we make delays based on TON, TOF, RTO and when delays follow one after another (sequential on or off) (sequential rising or falling), we get the correct time delays. See Y0->Y1-Y2 on upper picture.  

**v3.5.3 CONTRA**  