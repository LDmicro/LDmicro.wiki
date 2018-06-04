Read before:  
[Pull up resistor / Pull down resistor](http://www.resistorguide.com/pull-up-resistor_pull-down-resistor/)  

Note: Not all microcontroller ports have internal pull-up resistors. See datasheets of the controller.  
![pull_up](https://cloud.githubusercontent.com/assets/13471441/23991380/c99b133a-0a41-11e7-9eb0-232323e2732a.JPG)  

Port is an 8-bit bi-directional I/O port with internal pull-up resistors (selected for each pin separately).  
![image](https://cloud.githubusercontent.com/assets/13471441/21177191/bf915576-c1f2-11e6-805e-df66006c1281.png)  
By default, LDmicro enables all internal pull-up resistors on all digital **inputs X** (if pull-up resistor present in pin circuit).  

So when you need a button, you simply connect them to the microcontroller pins. Without any additional resistors, like here  
![image](https://cloud.githubusercontent.com/assets/13471441/21177324/5462475a-c1f3-11e6-9f91-02a4c657e06c.png)  
**1)** The buttons at the picture above are "Normally Open".  
When the button is unpressed, then pin input level is HI (near Vcc).  
When the button is pressed down, then pin input level is LO (near GND).  

Then you set checkbox 'Negated' to get normal logic (not inverted) in LD micro.  
And when you simulate "press" Xone, then the output level Xone is HI.  
![image](https://cloud.githubusercontent.com/assets/13471441/21178533/9e644812-c1f8-11e6-90c5-171b936207f2.png)  
Also, you should set checkbox 'Set Hi input level before simulation'. This sets input level according to real hardware schematic signal level.  
![image](https://cloud.githubusercontent.com/assets/13471441/21178030/5d3d4458-c1f6-11e6-85d2-cb6c00fd804d.png)  
If you not set Hi input level before simulation, then Xthree=0 is negated to 1 and start Tdebounce3.  
![image](https://cloud.githubusercontent.com/assets/13471441/21178228/3a0c71d8-c1f7-11e6-9dc4-bb1271c1f084.png)  

**2)** If used switch SW1 is "Normally Closed".  
When the button is unpressed, then pin input level is LO (near GND).  
When the button is pressed down, then pin input level is HI (near Vcc thru the internal pull-up resistor).  
![image](https://cloud.githubusercontent.com/assets/13471441/21180067/e8ade692-c1ff-11e6-9b31-09049fd16eae.png)  
Then in LDmicro, you do not need to negate input Xsensor to normal logic.  
![image](https://cloud.githubusercontent.com/assets/13471441/21180106/1bcd9d7e-c200-11e6-96ef-2378bba71b80.png)  

Use an external resistor RpuExt (See Figure 14.1), if there is no internal pull-up.  

**3)** There is a safety problem when using a pull-up resistor.  
When a contact is incorrectly configured as an output and set to 1(high level) and accidentally connected to the ground, the pin can grill.  
![image](https://user-images.githubusercontent.com/13471441/40920789-40877d48-6816-11e8-8a4a-ff445211825f.png)  

**4)** See also AN1785 [ESD and EOS Causes, Differences and Prevention](http://ww1.microchip.com/downloads/en/AppNotes/00001785a.pdf)  
