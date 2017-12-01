The simplest ladder diagram to sending Look-Up Table data to UART is  
![lut0.ld](https://user-images.githubusercontent.com/13471441/33365845-2f039d34-d4f2-11e7-9b9b-94a4bc3d683b.png)  
In simulation mode, it looks like this  
![lut0.ld](https://user-images.githubusercontent.com/13471441/33365564-44e28684-d4f1-11e7-85bc-1270aa3c8941.png)  

But there is a nuance associated with PLC Cycle Time and UART Baud Rate  
![default](https://user-images.githubusercontent.com/13471441/33367853-9b278b78-d4f8-11e7-8cc0-3e9a66e58311.png)  
![lut1.ld](https://user-images.githubusercontent.com/13471441/33373115-248cdb10-d509-11e7-9230-5dbd91d43fcb.png)  

**A)** The symbol transmission time is about **2 ms** and less than the PLC cycle time **3 ms**.  
Data transmitting driven by PLC cycle time, sends the symbols at regular intervals.  
![default](https://user-images.githubusercontent.com/13471441/33370101-31cadcaa-d4ff-11e7-88ea-f724c96cc534.png)  
Enlarged view.  
Ybusy - yellow.  
Yinc - blue.  
UART TX - red.  
Ycycle - green.  
![default](https://user-images.githubusercontent.com/13471441/33370561-8f13198a-d500-11e7-9a97-79a76506b119.png)  

**B)** The symbol transmission time is about **2 ms** and less than the PLC cycle time **1 ms**.  
Data transmitting driven by UART baud rate, sends the symbols at irregular intervals, but faster.  
![default](https://user-images.githubusercontent.com/13471441/33370122-47ebdf3e-d4ff-11e7-8f75-2ef5cc2ac5ea.png)  
Enlarged view.  
![default](https://user-images.githubusercontent.com/13471441/33371991-29504a28-d505-11e7-9840-ab34cc6a0d67.png)  

Both cases work correctly in LDmicro.  

[LUT.ZIP](https://github.com/LDmicro/LDmicro/files/1513575/LUT.ZIP)  

Any questions to LDmicro.GitHub@gmail.com  
