There are minimal changes from the previous [scheme](https://github.com/LDmicro/LDmicro/wiki/UART-communication-FAQ).  
![image](https://user-images.githubusercontent.com/13471441/45032151-a57fe380-b059-11e8-865d-9131cb78ad09.png)  

**1)** But now we will transmit the variable with 3 bytes length.
![image](https://user-images.githubusercontent.com/13471441/45033038-027c9900-b05c-11e8-93ff-19536cbad08b.png)  
The parameter "Wait until all bytes are transmitted:" is 0, so one byte is transmitted per a PLC cycle. Sender work: busy during 3 PLC cycles and 1 PLC cycle is ready to send.  
![image](https://user-images.githubusercontent.com/13471441/45036600-956e0100-b065-11e8-8e6e-32fc38acb9fc.png)  
Receiver work: Yreceived(Yrecv) is true after all 3 bytes are received.  

**2)** The parameter "Wait until all bytes are transmitted:" is changed to 1, so all bytes are transmitted at a time. Sender work: sends 3 bytes per one PLC cycle and one PLC cycle is ready for sending.  
![image](https://user-images.githubusercontent.com/13471441/45037840-96ecf880-b068-11e8-8f05-53ec32253bb1.png)  
Receiver work: Yreceived(Yrecv) is true after all 3 bytes are received. Slave PLC cycle time is increased to 20 ms.    
[uart5.zip](https://github.com/LDmicro/LDmicro/files/2349287/uart5.zip)  

https://en.wikipedia.org/wiki/Polling_(computer_science)  
