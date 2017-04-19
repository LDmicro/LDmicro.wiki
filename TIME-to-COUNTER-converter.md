The ladder diagram element **TIME to COUNTER converter** makes it easy to make time intervals with varies lengths.  

**1)** There are several ways to make intervals. For example:  
Meander 100 ms LO + 100 ms HI.  
![image](https://cloud.githubusercontent.com/assets/13471441/25096975/35525e12-23ab-11e7-9330-b422a1a4d16c.png)  
Y1- yellow, Y2-blue, Y3-magenta, Y4-green.
![image](https://cloud.githubusercontent.com/assets/13471441/25097117/cc2bc602-23ab-11e7-8a2b-a2f21e71081c.png)  

**2)** Period is 100 ms, HI level is PLC cycle time = 10 ms.  
![image](https://cloud.githubusercontent.com/assets/13471441/25097488/71988bc4-23ad-11e7-8725-9b7575c2be6f.png)  
Y1- yellow, Y2-blue, Y3-magenta, Y4-green.
![image](https://cloud.githubusercontent.com/assets/13471441/25097438/365e7c9e-23ad-11e7-8640-7b4d78e879a3.png)  
[times.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-emZaVzQ4Tkt4RG8/view?usp=sharing)  

The problem is that the **TON, TOF, RTO, TCY** timers has constant timer period, calculated in compile time of LD 
and you can not change the timer period during the HEX program execution time.  

Variant №3 uses a variable and variant №4 uses a counter to generate time interval and allow change it value during runtime. You may change the period (frequency) or duty of the signal.  
You can use the **CTU, CTD, CTC, CTR** counters or general variable of LDmicro to generate time intervals of variable length. But you must calculate proper counter value, depending on PLC Cycle Time. If you change the PLC Cycle Time, you should recalculate the counter value based on PLC Cycle Time.  

**3)** In this example we change the period(frequency) of signal.  
The **TIME to COUNTER converter** calculate period value used as Timers and save it in variable to use it in Counters.  
![image](https://cloud.githubusercontent.com/assets/13471441/25042320/cf5c0f5a-211f-11e7-9de6-8253e2f0c718.png)  

When you power on the schema, you get the output signal Yvar 10 Hz (100 ms).  
![image](https://cloud.githubusercontent.com/assets/13471441/25040873/cedadae4-2114-11e7-9ae1-c8d0c962768e.png)  
When you press the Xplus button 5 times, you get the output signal Yvar 5 Hz (200 ms).  
![image](https://cloud.githubusercontent.com/assets/13471441/25040965/5072d7be-2115-11e7-8bdd-5161cb2aacd9.png)  
When you press the Xminus button 5 times, you get the initial output signal Yvar 10 Hz (100 ms).  
LD, asm, hex, Proteus in [time2counter.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-bHB1U2g1cjdQd1E/view?usp=sharing)  

**4)** Yvar is a PWM signal with 5Hz period and a resolution in the variable Tmax (200).  
![image](https://cloud.githubusercontent.com/assets/13471441/25175782/ad4af758-2504-11e7-8832-4910f02ddca8.png)  
You can change duty cycle of output sygnal Yvar from 0% to 100%.  
![image](https://cloud.githubusercontent.com/assets/13471441/25175247/c7988e38-2502-11e7-9881-c2faa688d951.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/25175337/0f9f62c4-2503-11e7-9cfa-b28d091e24bd.png)  
[TIME2COUNTER_duty.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-aFVRd19nS0s2WTg/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com.  
