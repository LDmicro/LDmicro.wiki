Consider the issue of data transmission and echo(the same data) reception between two microcontrollers.  
The first microcontroller is a "master", it starts the communication, sends data and catches the echo-answer from the second microcontroller.  
The second microcontroller is "slave", it listens to the master, receives the data, and answers as fast as possible.  
 
Let's view the minimal schematic. One wire connects the master's TX pin to the slave's RX pin and other wire connects the slave's TX pin to the master's RX pin.  
![image](https://user-images.githubusercontent.com/13471441/44084006-3c80811a-9fbe-11e8-9238-b165284c9abf.png)  

**1)** One UART transmission per two PLC cycle time.  
PLC cycle time is 10ms, UART baud rate is 9600bps.  
![image](https://user-images.githubusercontent.com/13471441/44091575-961481dc-9fd6-11e8-9a98-a766517c736c.png)  
PLC cycle time is bigger than the UART transmission time.  
![image](https://user-images.githubusercontent.com/13471441/44088141-bc46f0f8-9fca-11e8-9cb4-fc3a9dbc739c.png)  
The UART SEND operation sends a byte and immediately checks the UART busy flag when the transmission is performed, so the busy flag is true during the full PLC cycle. In the next PLC cycle the busy flag is true, and transmit is skipped.  

**2)** One UART transmission per a one PLC cycle.  
Checks the ready flag instead of the busy flag.  
PLC cycle time is 10ms, UART baud rate is 9600bps.  
![image](https://user-images.githubusercontent.com/13471441/44091510-590620fc-9fd6-11e8-8815-d11c49cdffb0.png)  
PLC cycle time is bigger than the UART transmission time.  
![image](https://user-images.githubusercontent.com/13471441/44091428-0e370870-9fd6-11e8-8873-dad427a1c650.png)  
The UART transmission time is short, so UART is ready to send a data every PLC cycle. Transmission takes place each PLC cycle.   

**3)** Both LD's examples(the 1) and 2) ) are also operable if the PLC cycle time is shorter than the UART transmission time.  
PLC cycle time is 1ms, UART baud rate is 1200bps.  
![image](https://user-images.githubusercontent.com/13471441/44095599-e8c9d4bc-9fe1-11e8-8d62-db90f8652833.png)  
UART data is transmitted by a continuous stream, however, we see the signals Yready and Yreceived every 8 PLC cycles. 
The transmission takes 8 PLC cycles.  

[part 2](https://github.com/LDmicro/LDmicro/wiki/UART-communication-FAQ-part-2)  
