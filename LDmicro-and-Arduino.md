LDmicro provide **two ways** for Arduino boards users:  
**1.** User **develop** ladder logic diagramm (LD file),  
 LDmicro **"Compile"** LD to HEX file,  
 external programmer **burn** HEX file to the Arduino board.  
 See [HOW TO: Using LDmicro and Arduino board without an Arduino software](https://github.com/LDmicro/LDmicro/wiki/HOW-TO:-Using-LDmicro-and-Arduino-board-without-an-Arduino-software)  
**2.** User **develop** ladder logic diagramm (LD file),  
 LDmicro **generate** Arduino Sketch( INO,CPP,H files),  
 Arduino IDE **"Verifi/Compile"** Sketch( INO,CPP,H files) to Sketch.INO.HEX file,  
 Arduino IDE **"Upload"** Sketch.INO.HEX file to the Arduino board using bootloader,  
 **OR** Arduino IDE **"Upload Using Programrer"** Sketch.INO.HEX file to the Arduino board using an external programmer.  
 See [HOW TO: Integrate LDmicro and Arduino software](https://github.com/LDmicro/LDmicro/wiki/HOW-TO:-Integrate-LDmicro-and-Arduino-software)  

For example:  
**First way.**  
**1. 1.** LDmicro can generate a HEX file directly for many Arduino boards.  
![ldmicro_arduino](https://user-images.githubusercontent.com/13471441/26970497-47a6699c-4d12-11e7-8cb9-210455913527.JPG)  
You should select proper processor in LDmicro. See [Compare Arduino board specs](https://www.arduino.cc/en/Products/Compare)  
For "Arduino UNO" board you should select "Atmel AVR ATmega328 28-PDIP" in LDmicro.  
![image](https://user-images.githubusercontent.com/13471441/26941339-d6972466-4c86-11e7-80ed-c7b1fb55560e.png) 
![image](https://user-images.githubusercontent.com/13471441/26972045-91cf015e-4d18-11e7-9f08-49141f436624.png)  

**1. 2.** Burning HEX to the Arduino board with an external programmer. Like:  
**1.2.1.** Console utility AVRDUDE - AVR Downloader/UploaDEr  
[Avrdude Summary](http://savannah.nongnu.org/projects/avrdude)  
[Avrdude Homepage](http://www.nongnu.org/avrdude)  
[Parallel Port Programmer](https://www.arduino.cc/en/Hacking/ParallelProgrammer)  
**1.2.2.** You can see a lot of external programmers in AVR Studio  
 menu Tools->Program AVR->Connect...  
![image](https://user-images.githubusercontent.com/13471441/26976570-060d2000-4d2d-11e7-89ef-3d5d1f0d397c.png)  
![image](https://user-images.githubusercontent.com/13471441/26976836-51ab80e6-4d2e-11e7-82eb-ad9562f040a7.png)  
**1.2.x.** Please propose your AVR burn programmer.  
  

  
**Second way.**  
**2. 1.** LDmicro can generate Arduino Sketch( INO,CPP,H files).  
![image](https://user-images.githubusercontent.com/13471441/26977118-649a3a34-4d2f-11e7-8681-3e008d51c280.png)  
The generated Arduino Sketch will be the same for all Arduino boards.  
You must provide an I/O pin mapping for your Arduino board in generated ladder.h,  
![image](https://user-images.githubusercontent.com/13471441/26977530-e5dd1afc-4d30-11e7-9955-255b1cbaa0d7.png)  
then "Verifi/Compile",  
then "Upload" thru bootloader.  
**2. 2.** Also you can use external programmer from the paragraph **1. 2.**  
 via Arduino IDE menu **Sketch->Upload Using Programrer**.  
**2. 3.** [Debug Arduino with Proteus](http://www.thinkcreate.org/index.php/debug-arduino-with-proteus)  

IMHO, First way more simple, second way more complicated, but more flexible and universal.  

The choice is yours.  
Any questions to LDmicro.GitHub@gmail.com  


