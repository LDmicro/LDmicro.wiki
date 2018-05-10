This page caused by [LDmicro Forum - Effect of open circuit element on compiled code](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7261&tt=1525673133)  
* How does the 'OPEN CIRCUIT' element in a ladder diagram is compiled to the hex code?  
The 'OPEN CIRCUIT' element differs from the break-out of the current flow circuit in a real scheme.  
The output condition of an 'OPEN CIRCUIT' is always false. It affects the input of the next element in the rung.  
The calculation sequence is not braked(not interrupted), it continues with a 'false' input state for the following elements of the rung.  

* Is the code for the rung containing the 'OPEN CIRCUIT' is included or excluded in the final hex file?  
The code for the rung containing the 'OPEN CIRCUIT' is included in the final hex file fully.  

* I can see the possibility if the 'OPEN CIRCUIT' element is within a compound ladder rung but what happens when the entire rung is effectively disabled by the open circuit element?  
Instructions are compiled (and then executed in the microcontroller) following the ladder diagram, from left to right and from top to bottom. 

* Note 1.a: The normal 'COIL' element transfers the input state to the output pin of the MCU without fail.  
This example demonstrates a non-obvious switching of the signal level at the output pin Y1.  
![default](https://user-images.githubusercontent.com/13471441/39770673-5e6bb7f8-52f8-11e8-95c5-f65d0bfb1aa4.png)  
[OPEN_CIRCUIT.ZIP](https://github.com/LDmicro/LDmicro/files/1984924/OPEN_CIRCUIT.ZIP)  

* Note 1.b: Similarly Y1 switching take place when the MASTER CONTROL RELAY element used.  
![default](https://user-images.githubusercontent.com/13471441/39898941-cf4b7b0a-54c1-11e8-9c4d-328075aa286e.png)  

* Note 2: Please add more examples.

* 'SHORT CIRCUIT' element does not change the hex code of the rung. It needs only for cover(wrap over) the 'OPEN CIRCUIT' element.  

Any questions welcome to the forum or LDmicroGitHub@gmail.com  

