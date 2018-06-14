Discussion at the [LDmicro Forum - How to measure battery voltage using ATmega8 processor](http://cq.cx/ladder-forum.pl?action=viewthread&parent=6675&tt=1528416964)  
[AN546 Using the Analog-to-Digital (A/D) Converter](http://ww1.microchip.com/downloads/en/AppNotes/00546e.pdf)  
* **Internal Voltage Reference**
  
ATmega8 operating voltages are Vcc = 2.7-5.5V.  
The AVCC pin on the device should be connected to the digital VCC supply voltage via an LC network L1-C1.  
Internal Voltage Reference Vref = 2.56V +/-10% with external capacitor C2 at AREF pin is selected.  
To select the internal voltage reference, see [ADC Voltage Reference](https://github.com/LDmicro/LDmicro/wiki/ADC-Voltage-Reference).  
R1-R2 is measurement divider to avoid Vadc2 > Vref.  
SW1 and RV1 - the simulation model of a battery.  
![image](https://user-images.githubusercontent.com/13471441/41354403-98d122b6-6f27-11e8-97b8-d9bd88ef0dcc.png)  
To calculate the value of Vcc, two "magic" constants are used: a multiplier and a divider.  
They are calculated for Vref = 2.56V. If the Vref of your MCU is different, you need to change the divider.  
![image](https://user-images.githubusercontent.com/13471441/41354980-0a4052e0-6f29-11e8-91a3-7aef83a6642a.png)  
Also, to control the LEDs, you can compare Vcc with a value of 30 (3V), 40 (4V), 50 (5V) instead of using the raw ADC value.  
The additional calculation in the table.  
![image](https://user-images.githubusercontent.com/13471441/41354859-b9792396-6f28-11e8-8427-1dd03a37af30.png)  
[adc battery voltage.zip](https://github.com/LDmicro/LDmicro/files/2098349/adc.battery.voltage.zip)  

* **External Reference Voltage**

Try to use LM385 from AN546.  
Reference voltage of LM385 is 1.2V +/-1%.  
![image](https://user-images.githubusercontent.com/13471441/41408501-93e409f8-6fdb-11e8-9226-d053f4e83703.png)  
![image](https://user-images.githubusercontent.com/13471441/41408535-aef4435c-6fdb-11e8-8ba5-38eff9ca6dfc.png)  
![image](https://user-images.githubusercontent.com/13471441/41408684-2c332efa-6fdc-11e8-811c-1bf95d2d65f6.png)  
[adc battery voltage ext ref.zip](https://github.com/LDmicro/LDmicro/files/2102039/adc.battery.voltage.ext.ref.zip)  
[Series Voltage References](http://www.analog.com/en/products/analog-functions/voltage-references/series-voltage-references.html)  

Any questions to LDmicro.GitHub@gmail.com
