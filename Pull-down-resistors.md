See [Pull-up resistors](https://github.com/LDmicro/LDmicro/wiki/Pull-up-resistors)  

There is a safety problem when using a pull-down resistor.  
When a contact is incorrectly configured as an output and set to 0(low level) and accidentally connected to the power, the pin can grill.  
![image](https://user-images.githubusercontent.com/13471441/40922382-b4a80f90-681a-11e8-92f5-1cdf507864ef.png)  

**Part 2.**  
Here you can see a simple OR circuit with two types of pull-up(down) resistors.  
The PD0 input has a pull-up resistor, and the PD1 input is connected to a pull-down resistor.  
When buttons are unpressed.  
![image](https://user-images.githubusercontent.com/48811061/60420474-84900c80-9bf0-11e9-874e-933458630d30.png)  
You must use an inverting contact element in LDmicro when a pull-up resistor is used to bring the signal to a normal(positive) logic.  
![image](https://user-images.githubusercontent.com/48811061/60422809-77c1e780-9bf5-11e9-9a3e-b265b31c7164.png)  
![image](https://user-images.githubusercontent.com/48811061/60420986-945c2080-9bf1-11e9-9e3e-a3e92b057a58.png)  

When buttons are pressed.
![image](https://user-images.githubusercontent.com/48811061/60420889-670f7280-9bf1-11e9-9f7b-d8df73f9e4bb.png)  
![image](https://user-images.githubusercontent.com/48811061/60421086-c53c5580-9bf1-11e9-8df3-7390b32b7c85.png)  
