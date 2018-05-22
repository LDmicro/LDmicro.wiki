* **Example 1.**  PIC16F887: The general-purpose variable as the indirect address.  
The variable name that begins with a '#' character and subsequent as a general-purpose variable name treated as the indirect address of hardware register.  
Variable #Caddr treated as the indirect address of hardware register PORTA = 0x05.  
Address 0x05 is stored in general-purpose variable Caddr.  
The operation MOV #Caddr = 0x07070707 writes to the ports: #PORTA = 7; #PORTB = 7; #PORTC = 7; #PORTD = 7.  
![default](https://user-images.githubusercontent.com/13471441/40349748-360f09b4-5db0-11e8-92b1-737e7f7f21e3.png)  
![default](https://user-images.githubusercontent.com/13471441/40350170-a05f6f10-5db1-11e8-923d-b1164c4285c0.png)  
[portsPIC16F887_1.zip](https://github.com/LDmicro/LDmicro/files/2025600/portsPIC16F887_1.zip)  

* **Example 2.**  PIC16F887: The counter as the indirect address.  
![default](https://user-images.githubusercontent.com/13471441/40352957-ecd95ffc-5db8-11e8-822d-1f381872fa58.png)  
![default](https://user-images.githubusercontent.com/13471441/40353145-6f598dc6-5db9-11e8-894c-ae186df0fea8.png)  
[portsPIC16F887_2.zip](https://github.com/LDmicro/LDmicro/files/2025847/portsPIC16F887_2.zip)  

* **Example 3.**  PIC16F887: Copying from an indirect address to an indirect address.  
![default](https://user-images.githubusercontent.com/13471441/40353611-958ba6cc-5dba-11e8-853f-b21bc7018871.png)  
![default](https://user-images.githubusercontent.com/13471441/40353729-db3aedcc-5dba-11e8-8787-ae78c8b80e83.png)  
[portsPIC16F887_3.zip](https://github.com/LDmicro/LDmicro/files/2025891/portsPIC16F887_3.zip)  

* **Example 3.**  ATmega2560: Copying from an indirect address to an indirect address.  
![default](https://user-images.githubusercontent.com/13471441/40354748-4053f5c6-5dbd-11e8-8379-e6369791d87a.png)  
![default](https://user-images.githubusercontent.com/13471441/40354894-aab0095a-5dbd-11e8-8424-f6df5f28b042.png)  
[portsATmega2560_1.zip](https://github.com/LDmicro/LDmicro/files/2025975/portsATmega2560_1.zip)  


