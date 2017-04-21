The **GOTO(N)** instruction causes jump to rung N.  
If N == 0 then program jumps to the begin of PLC cycle: checks the PLC timer, CLRWDT, run LD from rung 1.  
If N < 0 then program jumps to the address 0 - soft reset of MCU.  
If N more then number of rungs then program skips all rungs below.  
![image](https://cloud.githubusercontent.com/assets/13471441/25277806/d4656332-26a8-11e7-8aa6-052393359994.png)  
10 impulses 30us generated in loop.  
![image](https://cloud.githubusercontent.com/assets/13471441/25277823/e9b411e8-26a8-11e7-93c5-ced6123e7a3e.png)  
[goto.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-bnRuam4yTmRDRE0/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com
