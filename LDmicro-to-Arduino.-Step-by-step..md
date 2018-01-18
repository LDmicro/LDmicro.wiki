1. Download latest LDmicro release buildXXX.zip and samples.zip(optional) from  
https://github.com/LDmicro/LDmicro/releases  
![default](https://user-images.githubusercontent.com/13471441/35108796-2aa130be-fc7d-11e7-8bae-02d0303bf37e.png)  
2. Create directory 'LDmicro'.  
Extract zip files into directories 'LDmicro\buildXXX' and 'LDmicro\samples'.  
Create directory 'LDmicro\traffic' and copy 'LDmicro\samples\traffic.ld' to 'LDmicro\traffic'.  
![default](https://user-images.githubusercontent.com/13471441/35110668-0a879b7e-fc82-11e7-96c5-03961f05bc78.png)  
3. Start 'LDmicro\buildXXX\ldmicro.exe' or localized 'LDmicro\buildXXX\ldmicro-xx.exe'.  
Open 'LDmicro\samples\traffic.ld'.  
Select microcontroller 'Atmel AVR ATmega328 28-PDIP' for the 'Arduino UNO' board  
or 'Atmel AVR ATmega2560 100-TQFP' for the 'Arduino Mega 2560' board.  
![default](https://user-images.githubusercontent.com/13471441/35111640-5f047864-fc84-11e7-8bc2-9194a69c6914.png)  
4. Select the 'Compile Sketch for ARDUINO' menu  
![default](https://user-images.githubusercontent.com/13471441/35111948-3f72f2ea-fc85-11e7-96e9-835c215dcf30.png)  
Each compile time LDmicro.exe generates four files: 'traffic.cpp, traffic.h, ladder.h_, traffic.ino_'.  
After compilation, LDmicro.exe starts 'LDmicro\buildXXX\postCompile.bat'.  
**If not exist** 'ladder.h' file, then 'LDmicro\buildXXX\postCompile.bat' copies 'ladder.h_' to the 'ladder.h' file.  
**If not exist** 'traffic.ino' file, then 'postCompile.bat' copies 'traffic.ino_' to the 'traffic.ino' file.  
![default](https://user-images.githubusercontent.com/13471441/35112645-54de7102-fc87-11e7-8515-0b7598e2de31.png)  
Every compile time LDmicro **rewrites** the 'traffic.cpp, traffic.h' files and **does not touch** the 'traffic.ino, ladder.h' files.  
Usually, you do not edit 'traffic.cpp, traffic.h' files.  
You can edit 'traffic.ino' file.  
You **must provide** the I/O pin mapping for ARDUINO board in 'ladder.h'.  
5. Open 'LDmicro\traffic\ARDUINO\traffic\traffic.ino' by Arduino software.  
![default](https://user-images.githubusercontent.com/13471441/35121914-cdcf2ac0-fca5-11e7-8205-fa0c368ae573.png)  
Select the board.  
![default](https://user-images.githubusercontent.com/13471441/35122963-3363c7bc-fca9-11e7-9a82-8052c35fd915.png)  
Try 'Sketch->Verify/Compile' menu. Get an error.  
![default](https://user-images.githubusercontent.com/13471441/35122109-5b60bb74-fca6-11e7-8c29-888aae05bbd6.png)  
6. Look at  
![ard_mappin_168_328](https://user-images.githubusercontent.com/13471441/35122571-e396e800-fca7-11e7-9854-f834e265dc4d.jpg)  
Set proper in/out pins in 'LDmicro\traffic\ARDUINO\traffic\ladder.h' file, then recompile sketch.  
![default](https://user-images.githubusercontent.com/13471441/35123214-fbe5638a-fca9-11e7-8175-ce4dc6abeae5.png)  
7. Try 'Sketch->Upload' menu.  
8. Test work of boad.  

Any questions to LDmicro.GitHub@gmail.com  
