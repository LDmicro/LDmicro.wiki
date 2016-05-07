If you work with AVR, then you probably know about  
[AVR Downloader/UploaDEr](http://savannah.nongnu.org/projects/avrdude)  
[AVRDUDE - AVR Downloader/UploaDEr](http://www.nongnu.org/avrdude)   
and  
[AVRDUDESS – A GUI for AVRDUDE](http://blog.zakkemble.co.uk/avrdudess-a-gui-for-avrdude/).  
AVRDUDE is software for programming Atmel AVR Microcontrollers.  
Arduino, WinAvr and other software are executing AVRDUDE for programming MCU.  
For example, simplest hardware is [Arduino Parallel Port Programmer](https://www.arduino.cc/en/Hacking/ParallelProgrammer).  
![](https://www.arduino.cc/en/uploads/Hacking/programmer_schematic.jpg)  
Now in LDmicro, after you compile your ladder diagram and hex file was successfully created  
menu -> Compile -> Compile F5  
, then you can programming MCU via  
menu -> Compile -> Call flash.bat F6.  
![image](https://cloud.githubusercontent.com/assets/13471441/15088693/adf79a54-13f7-11e6-8ce0-788fe2e07703.png)  
AVRDUDE upload hex file directly into the MCU via an [ISP](https://www.google.com.ua/search?q=isp+connector) connector  
![image](https://cloud.githubusercontent.com/assets/13471441/14046204/b294f876-f297-11e5-983a-2658bcb6daea.png)  
without the bootloader.  
![image](https://cloud.githubusercontent.com/assets/13471441/14045104/07f76f32-f28f-11e5-8daa-fd09689a2e48.png)  
The flash.bat added to LDmicro project Reliase 3.2.0 and must be located in same directory where LDmicro.exe located.  
To restore the bootloader you can use Arduino or AVRDUDE.  
![image](https://cloud.githubusercontent.com/assets/13471441/14045787/f0e6a618-f294-11e5-8036-f79236301b2f.png)  
Be careful and cautious with MCU fuses. Arduino change MCU fuses.  
Any questions to LDmicro.GitHub@gmail.com  
