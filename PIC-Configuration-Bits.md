PIC Configuration Bits can be programmed or unprogrammed, to select various device configurations.  
Note: The erased (unprogrammed) value of the Configuration Bit is 1.  
These bits are mapped in program memory location (may be 0x2007, 0x8007, 0x01ff, 0x03ff, ..).  
Note: An address of configuration bits is beyond the user program memory space and can be accessed **only** during programming the processor.  
LDmicro generates a HEX file with predefined values of the configuration bits.  
The configuration bits of PIC16F828 has the predefined values 0x3F62.  
![image](https://cloud.githubusercontent.com/assets/13471441/22929398/27eb643e-f2c4-11e6-8c64-5979e760c309.png)  
In the HEX file configuration bits are stored in little endian byte order.   
![image](https://cloud.githubusercontent.com/assets/13471441/22929890/9595ceb4-f2c6-11e6-813a-7222601046f1.png)  
The pin RA5 function is _MCLR and is used for processor reset.  
Pin RA7 is OSC1 and RA6 is OSC2 and are used to connect the high speed crystal/resonator.  
![image](https://cloud.githubusercontent.com/assets/13471441/22929703/ad24ae84-f2c5-11e6-89f0-a9ae9a1f8f6b.png)  

[Mplabx:View and Set Configuration Bits](http://microchipdeveloper.com/mplabx:view-and-set-configuration-bits)  
![image](https://cloud.githubusercontent.com/assets/13471441/22886870/72aade58-f208-11e6-9a3e-1eae266b9150.png)  
[UsbPicProg a free and open source usb pic programmer](http://usbpicprog.org/)  
![image](https://cloud.githubusercontent.com/assets/13471441/22887578/4c1470a8-f20b-11e6-9bc0-c9525886c3f5.png)  

**Example 1**  
You can change the configuration bits to the value 0x3F50.  
![image](https://cloud.githubusercontent.com/assets/13471441/22931085/00d983aa-f2cc-11e6-9e04-0506a7105ab5.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/22931698/4789fd00-f2ce-11e6-8b7a-f0e6b0619dac.png)  
And you get **16 I/O pins** instead of 13 pins by default.  
Note: The pin RA5 can only be **input** pin.  

A software programmable dual-speed oscillator mode is provided when the PIC16F628 is configured in the INTOSC oscillator mode. This feature allows users to dynamically toggle the oscillator speed between **4 MHz and 48 kHz** nominal in the INTOSC_IO mode.  

Set new configuration bits to the 0x3F50 value and 4МHz crystal frequency in 'PLC configuration' dialog.  
![image](https://cloud.githubusercontent.com/assets/13471441/22931973/5b3dc718-f2cf-11e6-94b4-c1cd7336e657.png)  

To select oscillator speed 48 kHz 

**Example 2**  