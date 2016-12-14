Note: Not all microcontroller ports have a internal pull-up resistors. See datasheets of the controller.  

Port is an 8-bit bi-directional I/O port with internal pull-up resistors (selected for each bit).  
![image](https://cloud.githubusercontent.com/assets/13471441/21177191/bf915576-c1f2-11e6-805e-df66006c1281.png)  
By default LDmicro enables pull-up resistors on all digital inputs X.  

When you need a button, you simply connect them to the microcontroller pins. Like here  
![image](https://cloud.githubusercontent.com/assets/13471441/21177324/5462475a-c1f3-11e6-9f91-02a4c657e06c.png)  
When button is unpressed, then pin input level is HI (near Vcc).  
When button is pressed down, then pin input level is LO (near GND).  

![image](https://cloud.githubusercontent.com/assets/13471441/21178533/9e644812-c1f8-11e6-90c5-171b936207f2.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/21178030/5d3d4458-c1f6-11e6-85d2-cb6c00fd804d.png)  
If you not set Hi input level before simulation, then Xthree=0 is negate to 1 and start Tdebounce3.  
![image](https://cloud.githubusercontent.com/assets/13471441/21178228/3a0c71d8-c1f7-11e6-9dc4-bb1271c1f084.png)  

Use an external resistor, if there is no internal pull-up.  
