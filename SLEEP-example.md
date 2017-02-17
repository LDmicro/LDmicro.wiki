Work time (blinking Y1) is 3.5 s.  
SLEEP operation is implemented as Power-down Sleep Mode for AVR. See MCU datasheet.  
SLEEP operation don't affect MCU IO pins and others LDmicro operations.  
Wake up by external interrupt on INT0(PD2), INT1(PD3) pins.  
![image](https://cloud.githubusercontent.com/assets/13471441/20971716/272a77c4-bc9b-11e6-9ad7-ab9f0000d561.png)  

[SLEEP_328.ZIP](https://github.com/LDmicro/LDmicro/files/636842/SLEEP_328.ZIP)  

Tested in Proteus.  
Tested Atmega328 at Arduino Nano board.  

**Addition 1.** SLEEP operation is implemented for PIC's MCU.  
Tested only with PIC16F877 in Proteus.  
Wake-up owing to external interrupt on rising edge of RB0/INT pin.  
SLEEP operation don't affect MCU IO pins and others LDmicro operations.  

**Addition 2.** SLEEP operation is implemented for ATmega32U4.  
Tested in Proteus v8.4 [slep_ATmega32U4.zip](https://github.com/LDmicro/LDmicro/files/736348/slep_ATmega32U4.zip)  
Wake up by external interrupt on INT0(PD2), INT1(PD3) pins.  

**Addition 3.** WDT, LOCK, SLEEP operation is tested at PIC16F628.  

![image](https://cloud.githubusercontent.com/assets/13471441/22853667/533634cc-f065-11e6-93bc-189886647857.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/22853658/32acde40-f065-11e6-9007-24861f0dbe9b.png)  
[wdt_pic16f628.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-Qjd3Uld4RUl5aHM/view?usp=sharing)  

According to the Internet  
![avr sleep current](https://cloud.githubusercontent.com/assets/13471441/20973974/514de056-bca3-11e6-8470-113d4cdc7862.JPG)  
Any questions to LDmicro.GitHub@gmail.com  
