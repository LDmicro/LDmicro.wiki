The several coils with the same 'YName' can be mentally represented as one microchip with multiple inputs and one output.  
Normal and inverted input are directly transfers the input state (normal or inverted) to the output every time in every PLC cycle.  

This simple ladder diagram shows a side effect (flip-flop, jitter of the output signal). First, at the beginning of the PLC cycle, the output Y1 is reset to 0, and then the output Y1 is set to 1 and remains 1 to the end of the PLC cycle time.  
![image](https://user-images.githubusercontent.com/48811061/58259276-e309d580-7d7c-11e9-9aae-518c6bd59c15.png)  
![image](https://user-images.githubusercontent.com/48811061/58259368-0c2a6600-7d7d-11e9-8f30-5149eea5f5cf.png)  

When the input button is pressed, then output is inverted.  
![image](https://user-images.githubusercontent.com/48811061/58259463-3c720480-7d7d-11e9-86b2-cb67271c75f8.png)  
![image](https://user-images.githubusercontent.com/48811061/58259511-5d3a5a00-7d7d-11e9-99f5-13f637bc4624.png)  

To prevent the side effect, use an additional internal relay. All modification should be produced with the internal relay R1 and only one Y1 coil output will be on the ladder diagram. R1 has jitter, but Y1 is stable.  
![image](https://user-images.githubusercontent.com/48811061/58269603-97f9bd80-7d90-11e9-9fb3-ef0bb3eb0c14.png)  
