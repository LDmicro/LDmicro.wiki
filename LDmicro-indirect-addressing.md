* **Example 1.**  
The variable name that begins with a '#' character and subsequent as a general-purpose variable name treated as the indirect address of hardware register.  
Variable #Caddr treated as the indirect address of hardware register PORTA = 0x05.  
Address 0x05 is stored in general-purpose variable Caddr.  
The operation MOV #Caddr = 0x07070707 writes to the ports: #PORTA = 7; #PORTB = 7; #PORTC = 7; #PORTD = 7.  
![default](https://user-images.githubusercontent.com/13471441/40349748-360f09b4-5db0-11e8-92b1-737e7f7f21e3.png)  
![default](https://user-images.githubusercontent.com/13471441/40350170-a05f6f10-5db1-11e8-923d-b1164c4285c0.png)  
[portsPIC16F887_1.zip](https://github.com/LDmicro/LDmicro/files/2025600/portsPIC16F887_1.zip)  

* **Example 2.**  
