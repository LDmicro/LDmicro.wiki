It's possible!  
LDmicro typical workflow is:  
![plctime0](https://user-images.githubusercontent.com/13471441/31810555-e1257a1a-b584-11e7-8c20-cef7b9b00763.png)  
You can exclude PLC Cycle Time handling by prescribe the PLC Cycle Time as 0.  
![default](https://user-images.githubusercontent.com/13471441/31811477-626e9a86-b588-11e7-8b4f-245760866c87.png)  
Using the loop PLC = 0 leads to incorrect operation of the timers TON, TOF, etc, which based on pre definite PLC cycle time.  
**Advantages:** Fastest cycle time as possible. The timer (0 or 1) can be used to complete other tasks.  
**Disadvantages:** Timers (TON, TOF, RTO, TCY) does not work correctly! The actual PLC cycle time is unknown. The actual PLC cycle time is unstable [unstable PLC cycle time.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aFpCMUJXVjR1d28/view?usp=sharing)  

![plctime200us.png](https://user-images.githubusercontent.com/13471441/31813280-6eb62ace-b58e-11e7-881c-0dc9a74dd8f8.png)  


You can use PLC Cycle Time 0 in the simplest tasks.  
![image](https://cloud.githubusercontent.com/assets/13471441/25181756/39e604ee-251b-11e7-8190-7220bc44761e.png)  

Any questions to LDmicro.GitHub@gmail.com  
