A simple sample of the stopwatch.

Many MCU devices have a hardware UART/USART. You can connect UART to COM port of your PC and operate with your MCU via HyperTerminal(Putty etc).

Stopwatch has two buttons on board:  
1) Start/Stop/Continue  
2) Stop/Zero  
Output is via HyperTerminal.

You can send commands thru the HyperTerminal-UART into MCU.  
Character '1' is equivalent to Start/Stop/Continue button.  
Symbol '0' is equivalent to Stop/Zero button.  

![image](https://cloud.githubusercontent.com/assets/13471441/17451858/9d66f58c-5b72-11e6-9967-398cdd70d85a.png)  

Test ladder diagramm in simulation mode.  

![image](https://cloud.githubusercontent.com/assets/13471441/17451880/d2700106-5b72-11e6-8312-fcc4c0b1cc19.png)

Flash the MCU chip and connect to the PC COM port. Press Start button.

![image](https://cloud.githubusercontent.com/assets/13471441/17451895/f0a38616-5b72-11e6-9ee6-ba031ff05fe6.png)

[SWATCH1.ZIP](https://github.com/LDmicro/LDmicro/files/411788/SWATCH1.ZIP) has files ver01 and ver02 LD format.  
Jpeg's pictures shows difference between ver01 and ver02 of LD format.  
SWATCH1\PROTEUS directory in zip file contain Proteus_v7.1 project with PIC16F877A.  

Tested at Atmega328, Atmega8.

Any questions to Ihor Nehrutsa, LDmicro.GitHub@gmail.com.  

AVR users continue with [Stopwatch1 over UART, part 2](https://github.com/LDmicro/LDmicro/wiki/Stopwatch1-over-UART,---part-2)  
PIC users continue with [Stopwatch1 over UART, part 3](https://github.com/LDmicro/LDmicro/wiki/Stopwatch1-over-UART,-
part-3)  

