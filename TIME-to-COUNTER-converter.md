The ladder diagram element **TIME to COUNTER converter** makes it easy to make time intervals with varies lengths.  

The problem is that the **TON, TOF, RTO, TCY** timers has constant timer period, calculated in compile time of LD  
and you can not change the timer period during the HEX program execution time.  

You can use the **CTU, CTD, CTC, CTR** counters to generate time intervals of variable length. But you must calculate proper counter value, depending on PLC Cycle Time. If you change the PLC Cycle Time, you should recalculate the counter value based on PLC Cycle Time.  

The **TIME to COUNTER converter** calculate period value used as Timers and save it in variable to use it in Counters.  
![image](https://cloud.githubusercontent.com/assets/13471441/25042320/cf5c0f5a-211f-11e7-9de6-8253e2f0c718.png)  

When you power on the schema, you get the output signal Yvar 10 Hz (100 ms).  
![image](https://cloud.githubusercontent.com/assets/13471441/25040873/cedadae4-2114-11e7-9ae1-c8d0c962768e.png)  
When you press the Xplus button 5 times, you get the output signal Yvar 5 Hz (200 ms).  
![image](https://cloud.githubusercontent.com/assets/13471441/25040965/5072d7be-2115-11e7-8bdd-5161cb2aacd9.png)  
When you press the Xminus button 5 times, you get the initial output signal Yvar 10 Hz (100 ms).  
LD, asm, hex, Proteus in [time2counter.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-bHB1U2g1cjdQd1E/view?usp=sharing)  


Any questions to LDmicro.GitHub@gmail.com.  
