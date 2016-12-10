There are some cases that require attention when using PWM.  
PIC and AVR notes:  
1) In this case PWM duty 15% sets every PLC cycle time 3 ms.  
![image](https://cloud.githubusercontent.com/assets/13471441/21074902/8eecea62-bf0d-11e6-9ba4-335f1c343708.png)  
As you can see in the picture below, sometimes calculation and setting PWM duty overrides the expected PWM output impulse.  
![image](https://cloud.githubusercontent.com/assets/13471441/21074941/ace7187a-bf0e-11e6-98a8-1d7bbf290424.png)  
Solution: When the PWM duty is constant you can set it once.  
![image](https://cloud.githubusercontent.com/assets/13471441/21075030/cc86defc-bf10-11e6-89f6-91e3971a7d84.png)

PIC notes:
When two CCP modules are in a PWM mode, Timer2 is
the time-base for both PWM outputs. This means that
they will have the same PWM frequency and update
rates, as determined by the Timer2 prescaler and frequency
of the device.

AVR notes: