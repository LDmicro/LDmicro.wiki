PIC Configuration Bits can be programmed or unprogrammed, to select various device configurations.  
Note: The erased (unprogrammed) value of the Configuration Bit is **1**.  
These bits are mapped in program memory location (may be 0x2007, 0x8007, 0x01ff, 0x03ff, ..).  
Note: An address of configuration bits is beyond the user program memory space and can be accessed **only** during programming the processor.  
LDmicro generates a HEX file with predefined values of the configuration bits.  
For example, the configuration bits of **PIC16F628** has the predefined values **0x3F62**.  
![image](https://cloud.githubusercontent.com/assets/13471441/22929398/27eb643e-f2c4-11e6-8c64-5979e760c309.png)  
In the HEX file configuration bits are stored in little endian byte order.   
![image](https://cloud.githubusercontent.com/assets/13471441/22929890/9595ceb4-f2c6-11e6-813a-7222601046f1.png)  
By default, the pin RA5 function is _MCLR and is used for processor reset,  
pin RA7 is OSC1 and RA6 is OSC2 and are used to connect the high speed crystal/resonator.  
![image](https://cloud.githubusercontent.com/assets/13471441/22929703/ad24ae84-f2c5-11e6-89f0-a9ae9a1f8f6b.png)  

To calculate the configuration bits (word(s)), you can use several software products:  
[Mplabx:View and Set Configuration Bits](http://microchipdeveloper.com/mplabx:view-and-set-configuration-bits)  
![image](https://cloud.githubusercontent.com/assets/13471441/22886870/72aade58-f208-11e6-9a3e-1eae266b9150.png)  
[UsbPicProg a free and open source usb pic programmer](http://usbpicprog.org/)  
![image](https://cloud.githubusercontent.com/assets/13471441/22887578/4c1470a8-f20b-11e6-9bc0-c9525886c3f5.png)  

**Example 1**  
Demonstrates: PIC16F628 internal oscillator 48 kHz, 16 I/O pins, watchdog timer (WDT) resets processor from the programm deadlock (LOCK),  how determine the cause of the reset.  
You can change the configuration bits of **PIC16F628** to the value **0x3F54**.  
![image](https://cloud.githubusercontent.com/assets/13471441/23020716/060ac75e-f451-11e6-9f56-cf64d892affe.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23020776/54f82f0a-f451-11e6-8373-7b30beb4bc79.png)  
And you get **16 I/O pins** instead of 13 pins by default.  
Note: The pin RA5 can only be **input** pin.  

A software programmable dual-speed oscillator mode is provided when the PIC16F628 is configured in the INTOSC(INTRC_IO) oscillator mode. This feature allows users to dynamically toggle the oscillator speed between **4 MHz and 48 kHz** nominal in the INTOSC(INTRC_IO) mode.  

Set new configuration bits to the 0x3F54 value and 48 kHz MCU crystal frequency in 'PLC configuration' dialog.  
![image](https://cloud.githubusercontent.com/assets/13471441/23020969/3fab9f64-f452-11e6-8bbd-23cf8e2d0a73.png)  

After reset the internal precision oscillator provides a 4 MHz (nominal) system clock.  
To select oscillator speed 48 kHz you need to clear bit 3 OSCF: INTOSC Oscillator Frequency bit  
in PCON – POWER CONTROL REGISTER (ADDRESS: 8Eh).  
Element MOV(#0x8E:=0x03) copies 0x03 immediate value to the hardware PCON register to clear bit 3 and set bit 0 and bit 1.  
![image](https://cloud.githubusercontent.com/assets/13471441/23020877/ccc04554-f451-11e6-8105-9c0ccd86eda5.png)  
Tested in Proteus.  
![image](https://cloud.githubusercontent.com/assets/13471441/23031157/a6f9adca-f478-11e6-98cb-c7e5350df5f4.png)  
![image](https://cloud.githubusercontent.com/assets/13471441/23023226/2e135a52-f45d-11e6-9fd5-34542837bda7.png)  
LD,HEX,asm in [PIC16F628_48kHz.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-U29aTThsdkhwQWc/view?usp=sharing)  

**Example 2**  
Demonstrates: Select PIC16F819 internal oscillator 8 MHz, watchdog timer (WDT) resets processor from the programm deadlock (LOCK).  
The configuration bits of **PIC16F819** has the predefined values **0x3F42**.  
![image](https://cloud.githubusercontent.com/assets/13471441/23032361/bf0ef3f8-f47c-11e6-924f-2ff331e24aa5.png)  
You can change the configuration bits to the value **0x3F54**.   
![image](https://cloud.githubusercontent.com/assets/13471441/23032996/1f2d26ea-f47f-11e6-81a9-1f7ad24a299f.png)  
Set new configuration bits to the 0x3F54 value and 8 MHz MCU crystal frequency in 'PLC configuration' dialog.  
![image](https://cloud.githubusercontent.com/assets/13471441/23033174/c51a9a24-f47f-11e6-8364-90151012b439.png)  
After reset the internal precision oscillator provides a 31.25 kHz system clock. To select oscillator speed 8 MHz you need set  
bits 6-4 IRCF2:IRCF0: (Internal Oscillator Frequency Select bits)  
in OSCCON: OSCILLATOR CONTROL REGISTER (ADDRESS 8Fh). MOV(#0x8F:=0x70)  
![image](https://cloud.githubusercontent.com/assets/13471441/23041976/914d8696-f49f-11e6-89b1-f7af27a01146.png)  
Tested in Proteus.  
![image](https://cloud.githubusercontent.com/assets/13471441/23042240/8ddb85fc-f4a0-11e6-9920-4159514fb0e8.png)  
LD,HEX,asm in [PIC16F819_intosc8MHz.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-cDJZMm5vNGp6WUk/view?usp=sharing)  

[Editing PIC Configuration Bits (part 2)](https://github.com/LDmicro/LDmicro/wiki/PIC-Configuration-Bits-(part-2))  

Any questions to LDmicro.GitHub@gmail.com  
