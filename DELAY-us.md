The **DELAY(μs)** instruction causes a delay in μs. **DELAY(μs)** instruction does not use any timers/counters.  
The NOP and JMP(Current Address+1) instructions are used to make delay.  
![image](https://cloud.githubusercontent.com/assets/13471441/25054669/2f878ef8-2167-11e7-9253-253945c115e6.png)  
PLC Cycle Time is 50 μs (F= 20 kHz).  
![image](https://cloud.githubusercontent.com/assets/13471441/25054022/8f247cbc-2163-11e7-84c7-13c8604c1341.png)  
The (COIL(set) + COIL(reset)) process lasts about 1 μs (Yellow graph).  
![image](https://cloud.githubusercontent.com/assets/13471441/25054199/6f5e2ea4-2164-11e7-8806-2e69ba1ef25f.png)  
Delays are 1, 2, 3, 4 μs (Blue graph).  
![image](https://cloud.githubusercontent.com/assets/13471441/25054531/4cacc49a-2166-11e7-9342-2cd0a8237912.png)  
LD, asm, HEX, Proteus in [delay_us.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-ZFhDMjBETGlFUkk/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com  

[DELAY(us) with variable duration](https://github.com/LDmicro/LDmicro/wiki/DELAY(us)-with-variable-duration)  