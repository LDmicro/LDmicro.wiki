The ladder diagram element **TIME to COUNTER converter** makes it easy to make time intervals with varies lengths.  
The problem is that the **TON, TOF, RTO, TCY** timers has constant timer period, calculated in compile time of LD  
and you can not change the timer period during the HEX program execution time.  

You can use the **CTU, CTD, CTC, CTR** counters to generate time intervals of variable length. But you must calculate proper counter value, depending on PLC Cycle Time. If you change the PLC Cycle Time, you should recalculate the counter value based on PLC Cycle Time.  

![image](https://cloud.githubusercontent.com/assets/13471441/25040873/cedadae4-2114-11e7-9ae1-c8d0c962768e.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/25040965/5072d7be-2115-11e7-8bdd-5161cb2aacd9.png)  
