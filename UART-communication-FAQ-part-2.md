There are minimal changes from the previous [scheme](https://github.com/LDmicro/LDmicro/wiki/UART-communication-FAQ).  
![image](https://user-images.githubusercontent.com/13471441/45032151-a57fe380-b059-11e8-865d-9131cb78ad09.png)  
But now we will transmitt the variable with 3 bytes length.
![image](https://user-images.githubusercontent.com/13471441/45033038-027c9900-b05c-11e8-93ff-19536cbad08b.png)  
The parameter "Wait until all bytes are transmitted:" is 0, so one byte is transmitted per a PLC cycle. Sender work: busy during 3 PLC cycles and 1 PLC cycle is ready to send.  
![image](https://user-images.githubusercontent.com/13471441/45036600-956e0100-b065-11e8-8e6e-32fc38acb9fc.png)  
Receiver work: Yreceived(Yrecv) is true after all 3 bytes are received.  

https://en.wikipedia.org/wiki/Polling_(computer_science)
