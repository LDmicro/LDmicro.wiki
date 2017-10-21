Original "TOF 2.3V.ld"  
We can see Yled1 - output of the T2 TOF timer.  
![default](https://user-images.githubusercontent.com/13471441/31845586-eb40280c-b60a-11e7-94bf-263a49372f41.png)  

Modified 1 "TOF 2.3V modified 1.ld"  
![default](https://user-images.githubusercontent.com/13471441/31845657-e18dc5f2-b60b-11e7-8404-86885b9f880e.png)  
![default](https://user-images.githubusercontent.com/13471441/31846192-e2eb87ea-b610-11e7-92bb-b82c7952fbec.png)  
We can see Y1 - input of the T2 TOF timer. But it wrong.   
Y1 was reset, but TOF can see input low level in next PLC cycle, after 10 ms.  

Modified 2 "TOF 2.3V modified 2.ld"  
![default](https://user-images.githubusercontent.com/13471441/31846260-b69ecbd8-b611-11e7-880a-6095af63a860.png)  
Real Y1 - input of the T2 TOF timer.  
![default](https://user-images.githubusercontent.com/13471441/31846146-53536cc4-b610-11e7-8a8c-c218738d7bdc.png)  
So, v2.3 TOF shorter than those specified in the LD file at one PLC cycle time.  


