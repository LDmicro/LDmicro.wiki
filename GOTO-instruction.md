The **GOTO(N)** instruction causes jump to rung N.  
If N == 0 then program jumps to the begin of PLC cycle: checks the PLC timer, CLRWDT, run LD from rung 1.  
If N < 0 then program jumps to the address 0 - soft reset of MCU.  
If N more then number of rungs then program skips all rungs below.  
![image](https://cloud.githubusercontent.com/assets/13471441/25277806/d4656332-26a8-11e7-8aa6-052393359994.png)  
10 impulses 30us generated in loop.  
![image](https://cloud.githubusercontent.com/assets/13471441/25277823/e9b411e8-26a8-11e7-93c5-ced6123e7a3e.png)  
[goto.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-bnRuam4yTmRDRE0/view?usp=sharing)  

**LABEL and GOTO up and down the LD.**  
![image](https://cloud.githubusercontent.com/assets/13471441/25539021/d493d618-2c4d-11e7-8e6f-64b2d632c4bd.png)  
Both loop are present.  
![image](https://cloud.githubusercontent.com/assets/13471441/25539090/272141ae-2c4e-11e7-8e34-23446479d62e.png)  
Skipped the second loop.  
![image](https://cloud.githubusercontent.com/assets/13471441/25539144/706b61aa-2c4e-11e7-8010-63244ecf10aa.png)  
[goto2.zip](https://drive.google.com/file/d/0BxPM0nxFWWU-UFNxVGJYcV9FbzA/view?usp=sharing)  

Any questions to LDmicro.GitHub@gmail.com  
