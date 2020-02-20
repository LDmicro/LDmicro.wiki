It's possible!  
LDmicro typical workflow is:  
![plctime0](https://user-images.githubusercontent.com/13471441/31810555-e1257a1a-b584-11e7-8c20-cef7b9b00763.png)  
You can exclude PLC Cycle Time handling by prescribe the PLC Cycle Time as 0.  
![default](https://user-images.githubusercontent.com/13471441/31811477-626e9a86-b588-11e7-8b4f-245760866c87.png)  
**Note:** Using the loop PLC = 0 leads to incorrect operation of the timers TON, TOF, etc, which based on pre definite PLC cycle time.  
**Advantages:** Fastest cycle time as possible. The timer (0 or 1) can be used to complete other tasks.  
**Disadvantages:** Timers (TON, TOF, RTO, TCY) does not work correctly! The actual PLC cycle time is unknown. The actual PLC cycle time is unstable [unstable PLC cycle time.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aFpCMUJXVjR1d28/view?usp=sharing)  

You can use PLC Cycle Time 0 in the simplest tasks.  
![image](https://cloud.githubusercontent.com/assets/13471441/25181756/39e604ee-251b-11e7-8190-7220bc44761e.png)  
![plctimeIs0.png](https://user-images.githubusercontent.com/13471441/31814410-3b9e758e-b592-11e7-81a9-07d421cf91fd.png)  
PLC cycle time is 200 us  
![plctime200us.png](https://user-images.githubusercontent.com/13471441/31814542-ad70f43e-b592-11e7-9608-015f12eeefae.png)  


In this example, the PLC cycle time is exceeded in every third cycle.  
PLC cycle time is 200 us and DELAY(200 us)  
![default](https://user-images.githubusercontent.com/13471441/31815923-eaa250e2-b596-11e7-9d8e-9fd8f9eb1919.png)  
![plctime200us_delay200us.png](https://user-images.githubusercontent.com/13471441/31817253-e32b7a8c-b59b-11e7-8b1c-f5fff43ae174.png)  
**Note:** You can measure the YPlcCycleDuty frequency to determine the overflow of the PLC cycle time. In normal operation, the frequency of YPlcCycleDuty should be stable ( F = 1 / PLC cycle time ).  

The shortest cycle time depends on the complexity(number of rungs and elements) of your LD file.  
You can experimentally determine the shortest cycle time.  
1) Develope the full LD program.  
2) Set the YPlcCycleDuty checkbox in the menu->Settings->MCU Parameters.  
3) Decrease the cycle time.  
4) Measure(view on an oscilloscope) the frequency of YPlcCycleDuty.  
5) Go to #3) if the PLC cycle time is stable like in the picture [(see upper)](https://user-images.githubusercontent.com/13471441/31814542-ad70f43e-b592-11e7-9608-015f12eeefae.png).  

Any questions to LDmicro.GitHub@gmail.com  
