It's possible!  
LDmicro typical workflow is:  
![image](https://cloud.githubusercontent.com/assets/13471441/25180830/2d73228a-2518-11e7-9bb3-8cb7714f094b.png)  
You can exclude PLC Cycle Time handling by prescribe the PLC Cycle Time as 0.  
**Advantages:** Fastest cycle time as possible. The timer (0 or 1) can be used to complete other tasks.  
**Disadvantages:** Timers (TON, TOF, RTO, TCY) does not work correctly! The actual PLC cycle time is unknown. The actual PLC cycle time is unstable [unstable PLC cycle time.avi](https://drive.google.com/file/d/0BxPM0nxFWWU-aFpCMUJXVjR1d28/view?usp=sharing)  

You can use PLC Cycle Time 0 in the simplest tasks.  
![image](https://cloud.githubusercontent.com/assets/13471441/25181756/39e604ee-251b-11e7-8190-7220bc44761e.png)  

Any questions to LDmicro.GitHub@gmail.com  
