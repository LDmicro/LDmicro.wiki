Discussion at the [LDmicro Forum - How to measure battery voltage using ATmega8 processor](http://cq.cx/ladder-forum.pl?action=viewthread&parent=6675&tt=1528416964)  
ATmega8 operating voltages are Vcc = 2.7-5.5V.  
The AVCC pin on the device should be connected to the digital VCC supply voltage via an LC network L1-C1.  
Internal Voltage Reference Vref = 2.56V +/-10% with external capacitor C2 at AREF pin is selected.  
R1-R2 is measurement divider to avoid Vadc2 > Vcc.  
SW1 and RV1 - the simulation model of a battery.  
![image](https://user-images.githubusercontent.com/13471441/41352609-9ff98308-6f22-11e8-91a0-b0f6c6f369b6.png)  
