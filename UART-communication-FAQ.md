Consider the issue of data transmission and echo(the same data) reception between two microcontrollers.  
The first microcontroller is a "master", it starts the communication, sends data and catches the echo-answer from the second microcontroller.  
The second microcontroller is "slave", it listens to the master, receives the data, and answers as fast as possible.  
 
Let's view the minimal schematic. One wire connects the master's TX pin to the slave's RX pin and other wire connects the slave's TX pin to the master's RX pin.  
![image](https://user-images.githubusercontent.com/13471441/44084006-3c80811a-9fbe-11e8-9238-b165284c9abf.png)  

