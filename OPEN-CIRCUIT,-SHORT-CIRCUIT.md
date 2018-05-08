This page caused by [LDmicro Forum - Effect of open circuit element on compiled code](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7261&tt=1525673133)  
* How does the 'OPEN CIRCUIT' element in a ladder diagram is compiled to the hex code?  
The 'OPEN CIRCUIT' element differs from the break-out of the current flow circuit in a real scheme.  
The output condition of an 'OPEN CIRCUIT' is always false. It affects the input of the next element in the rung.  
The calculation sequence is not braked(not interrupted), it continues with a 'false' input state for the following elements of the rung.  

* Is the code for the rung containing the 'OPEN CIRCUIT' is included or excluded in the final hex file?  
The code for the rung containing the 'OPEN CIRCUIT' is included in the final hex file fully.  

* I can see the possibility if the 'OPEN CIRCUIT' element is within a compound ladder rung but what happens when the entire rung is effectively disabled by the open circuit element?  
Instructions are compiled (and then executed in the microcontroller) following the ladder diagram, from left to right and from top to bottom. 
