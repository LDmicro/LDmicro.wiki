This page caused by discussing:  
[LDmicro Forum - PLC and safety](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7061&tt=1520944054)  
[LDmicro Forum - set-reset](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7182&tt=1523711354)  

Classic PLC scan cycle is:  
![default](https://user-images.githubusercontent.com/13471441/39190695-caa0a80a-47dd-11e8-9292-8e59ec588996.png)  

LDmicro has no "Image register" to hold the inputs/outputs state. All input Contacts and output Coils refer **directly** to MCU pins.   
![default](https://user-images.githubusercontent.com/13471441/39185570-46f9c520-47d0-11e8-867e-6108c2450aa0.png)  
In this example X1 is read twice per PLC cycle, also Y1 is written twice per PLC cycle.  
Also, port A copied to port B twice per PLC cycle.  
![default](https://user-images.githubusercontent.com/13471441/39185412-c5c51504-47cf-11e8-8e07-7253d4b83891.png)  

This architecture has some advantages:
* short pulses inside the PLC cycle are allowed.  
![default](https://user-images.githubusercontent.com/13471441/39186434-128fcdea-47d3-11e8-98ac-6d2f136e09dd.png)  

Some disadvantages present:  
* TODO
Please send LD examples to LDmicro.GitHub@gmail.com  

You can use Classic PLC scan cycle style with LDmicro:  
![default](https://user-images.githubusercontent.com/13471441/39188440-7bda8056-47d8-11e8-890e-5730ab07e9b3.png)  

RS or SR trigger priority (by DanielH)
![default](https://user-images.githubusercontent.com/13471441/39189909-1fc3a91a-47dc-11e8-8561-1435a53260fe.png)  

[PLC and safety.zip](https://github.com/LDmicro/LDmicro/files/1942913/PLC.and.safety.zip)  

Thanks to Zdenek Hajek, DanielH.  
Any additions are welcome LDmicro.GitHub@gmail.com  
