**Example 1.** Debugging in Proteus.  
![default](https://user-images.githubusercontent.com/13471441/33474948-33ae2770-d685-11e7-95db-5474398c967a.png)  

![default](https://user-images.githubusercontent.com/13471441/33477575-d2459aa4-d68e-11e7-8ea2-b277db594508.png)  
The UART baud rate is too slow, there are omissions in the terminal output,  
YDisplayBusy is high level almost all the time.  
![default](https://user-images.githubusercontent.com/13471441/33477545-af993f7e-d68e-11e7-9328-7bb6a4c015a1.png)  

![default](https://user-images.githubusercontent.com/13471441/33478159-06762530-d691-11e7-99d0-729ab93297e3.png)  
After increasing the UART baud rate and speeding up the PLC cycle time, we get only  one omission at initialisation time.  
YPlcCycleDuty and YDisplayBusy has duty сycle near 50%.  
![default](https://user-images.githubusercontent.com/13471441/33478114-dc1509d2-d690-11e7-95b8-14e9240569d9.png)  
![default](https://user-images.githubusercontent.com/13471441/33478298-7d8ea372-d691-11e7-8fd3-e86d67f4d58a.png)  
![default](https://user-images.githubusercontent.com/13471441/33478327-980eed38-d691-11e7-91de-6188e3ed92f8.png)  
