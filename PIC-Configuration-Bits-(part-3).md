[See part 1](https://github.com/LDmicro/LDmicro/wiki/PIC-Configuration-Bits)  

**Example 5**  
**Q:** How to set **PIC12F683** internal oscillator 8 MHz?  
By default LDmicro sets PIC12F683 Configuration Bits to 0x3FC4 value.  
![default](https://user-images.githubusercontent.com/13471441/36888948-6e8c0fac-1e00-11e8-9733-626989bdefb5.png)  

The internal oscillator is selected. All pins configured as I/O. **Note: GP3 - only input.**  
![default](https://user-images.githubusercontent.com/13471441/36889590-60e63e24-1e03-11e8-95ea-a3e683accf6c.png)  
![default](https://user-images.githubusercontent.com/13471441/36889982-eb3eaba0-1e04-11e8-901f-87a0f35d5775.png)  

The Oscillator Control (OSCCON) register controls the system clock and frequency selection options.  
![default](https://user-images.githubusercontent.com/13471441/36891727-37ef4eb8-1e0b-11e8-852e-238b728c7b5a.png)  

To set the internal oscillator frequency to 8 MHz, write value 0x71 to address 0x8F.   
![default](https://user-images.githubusercontent.com/13471441/36892461-6d980896-1e0d-11e8-9bc3-d42fa20b2aa6.png)  

Any questions to LDmicro.GitHub@gmail.com  
