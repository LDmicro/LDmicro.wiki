You can use pair  
Transmitter / Receiver  
XY-FST(FS1000A) / XD-RF-5v,  
KST-TX01 / KST-RX806,  
etc...  
![image](https://cloud.githubusercontent.com/assets/13471441/20218816/0a89da22-a82f-11e6-8c60-b13799b153e4.png)  

One microcontroller reads state of DIP switches, codes the value with Manchester code and sends to other.  
Second microcontroller receives Manchester code, decodes it and puts it to LED-bar graph.  
Manchester coding needed because this transmitter/receiver pair lost connections if sends all zeros or ones in frame.  
[Manchester code](https://en.wikipedia.org/wiki/Manchester_code)

![rf1](https://cloud.githubusercontent.com/assets/13471441/20218897/69ed0804-a82f-11e6-9f4d-92dbf6ef7d38.JPG)  
LD, HEX, asm, Proteus project in zip [PIC16F628 RF1.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-N0xSNHBDSXZzM1k/view?usp=sharing)  

![rf2](https://cloud.githubusercontent.com/assets/13471441/20218912/7e30feb0-a82f-11e6-91e8-496090a0cd3a.JPG)  
LD, HEX, asm, Proteus project in zip [ATmega328 RF2.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-Q1NQTDBFU3JpUHc/view?usp=sharing)  
rf_s2.ld show debounce contacts delay in rung 8.  
rf_s.ld also show work of 7 Segment converter in LDmicro.  

Proteus RF models [Modulo_RF.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-Q1NQTDBFU3JpUHc/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com.