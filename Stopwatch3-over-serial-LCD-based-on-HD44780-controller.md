This article originated as a response to the theme on the LDmicro Forum.
[LDmicro Forum - which lcd](http://cq.cx/ladder-forum.pl?action=viewthread&parent=3084)

HITACHI HD44780U - Dot Matrix Liquid Crystal Display Controller/Driver
 [HD44780.pdf](https://github.com/LDmicro/LDmicro/files/552564/HD44780.pdf)  
SAMSUNG KS0066 - 16COM/40SEG Driver & Controller for dot matrix LCD 
 [ks0066.pdf](https://github.com/LDmicro/LDmicro/files/552571/ks0066.pdf)  
Angstrem An6866 - 16COM/40SEG LCD
 [An6866.pdf](https://github.com/LDmicro/LDmicro/files/552602/AN6866.pdf)  
Short command list:  
![v2 2-lcd-commands](https://user-images.githubusercontent.com/13471441/36196291-f092487a-1178-11e8-97bf-a00aef2afc90.jpg)  

[LCD Simulator](http://www.dinceraydin.com/djlcdsim/djlcdsim.html)  

This LCD is designed for LCD using Matrix Orbital Commands. https://www.matrixorbital.com/    
http://www.freewebs.com/x7jay7x/ (Sorry, this page was not found.)  
[Original x7jay7x files here.](https://drive.google.com/file/d/0BxPM0nxFWWU-al9ncXJmUW1ETEk/view?usp=sharing)  
serial_lcd v2_2  
![serial_lcd v2_2](https://cloud.githubusercontent.com/assets/13471441/19726321/0123e61a-9b93-11e6-99e3-201e0ff83207.jpg)  
![ttl_rs232-lcddisplay](https://user-images.githubusercontent.com/13471441/36268154-7dd4367a-127e-11e8-9f58-a3596e473a20.jpg)  
Original HEX for PIC16F628 [LCDSERIAL628-v2_2.zip](https://github.com/LDmicro/LDmicro/files/552845/LCDSERIAL628-v2_2.zip)  
Modified HEX for PIC16F628 with MCRL enabled on RA5 pin [LCDSERIAL628-v2_2_MCLRE.zip](https://github.com/LDmicro/LDmicro/files/552844/LCDSERIAL628-v2_2_MCLRE.zip)  

![image](https://cloud.githubusercontent.com/assets/13471441/19720933/e017fe76-9b78-11e6-8e87-7b085a031166.png)  
![swatch3](https://cloud.githubusercontent.com/assets/13471441/19720737/0fb44956-9b78-11e6-8e98-05ba989c3c31.JPG)  

LD, asm, hex, Proteus7 model and others files in zip.  
[SWATCH3.ZIP](https://github.com/LDmicro/LDmicro/files/553261/SWATCH3.ZIP)  
Any questions to LDmicro.GitHub@gmail.com.  

Special thanks to Mr.Alex & Mr.MGP who tested in hardware on PIC16F877, PIC16F628.  
![20161011_174508](https://cloud.githubusercontent.com/assets/13471441/19721565/7922fc54-9b7b-11e6-86d9-8ddd42bb7fbd.jpg)  
Alex woweadorxd@gmail.com, alexchoen@hotmail.com  
See video at https://www.youtube.com/watch?v=GC_WkkAQ6Pk&feature=youtu.be  
MGP mgpelec@gmail.com  

This is an example of the program for 4x20LCD.  
[swatch3-4x20LCD.zip](https://github.com/LDmicro/LDmicro/files/557867/swatch3-4x20LCD.zip)  
The program can run faster when you send "STOPWATCH" and "LDmicro V4.0.6" once at startup, but this example how to program each line of LCD.  
See video at https://youtu.be/mur5syFZRNw