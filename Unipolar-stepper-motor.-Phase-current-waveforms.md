![unipolar](https://cloud.githubusercontent.com/assets/13471441/22584667/43f70c58-e9fc-11e6-9cff-93134722b427.GIF)  
This picture is taken from the page [Stepper motor](https://en.wikipedia.org/wiki/Stepper_motor)  
![image](https://cloud.githubusercontent.com/assets/13471441/22568901/3bbb843c-e99e-11e6-96f7-158882e5fac4.png)  

**Wave drive (one phase on).**  
Motor produces significantly less than rated torque. 
![image](https://cloud.githubusercontent.com/assets/13471441/22569073/dd9e2552-e99e-11e6-9009-a0280337b486.png)  
Speed of rotation is constant and setted by the T1 TCY timer.  
Xdir button sets the direction of rotation of motor: the direct direction  
![image](https://cloud.githubusercontent.com/assets/13471441/22569212/53ace864-e99f-11e6-9eaa-696bdca20002.png)  
and reverse direction.  
![image](https://cloud.githubusercontent.com/assets/13471441/22569234/724fd894-e99f-11e6-9612-902868e69623.png)  
[STEP_WAVE.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-NHlpMGViczlxME0/view?usp=sharing)

**Full-step drive (two phases on).**  
Rotational speed and number of steps  is same as the wave drive.  
Motor can provide its maximum rated torque.  
![image](https://cloud.githubusercontent.com/assets/13471441/22569893/f7227494-e9a1-11e6-9d10-9ea582ae30c8.png)  
Direction: right.  
![image](https://cloud.githubusercontent.com/assets/13471441/22570004/4d09e536-e9a2-11e6-89c7-1599001449a2.png)  
Direction: left.  
![image](https://cloud.githubusercontent.com/assets/13471441/22570088/a2650c4a-e9a2-11e6-88c8-dbedc66d9161.png)  
[STEP_FULL.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-ZzB3WENzNFBYQkE/view?usp=sharing)

**Half-stepping (one-two-one-two... phases on).**  
![stepperfullhalf](https://cloud.githubusercontent.com/assets/13471441/22585652/8076b002-ea01-11e6-94dc-9ae71d491e52.JPG)  
The angular resolution is increased twice.  
Number of steps increased twice, speed decreased twice (with same T1 TCY timer).  
Engine torque is smaller (about 70%) in a position in which only one phase is turned on.  
![image](https://cloud.githubusercontent.com/assets/13471441/22570928/2bbde5ea-e9a6-11e6-8ddd-32af187717ed.png)  
Forward.
![image](https://cloud.githubusercontent.com/assets/13471441/22570889/0274ab10-e9a6-11e6-9688-50ddc9f0427c.png)  
Backward.
![image](https://cloud.githubusercontent.com/assets/13471441/22571001/78c8a6b8-e9a6-11e6-9416-629791697541.png)  
[STEP_HALF.ZIP](https://drive.google.com/file/d/0BxPM0nxFWWU-NGFBTm1fbm5qZ3M/view?usp=sharing)

Unipolar schematics for wave, full-step and half-step drives are identical. [See](https://www.google.com.ua/search?q=unipolar+stepper+motor+driver+circuit+using+mosfet&newwindow=1&rlz=1C1AOHY_ruUA708UA708&espv=2&biw=1280&bih=929&source=lnms&tbm=isch&sa=X&ved=0ahUKEwi22eXow_LRAhWEApoKHUt5BQ4Q_AUICCgB)  

Unipolar driver more simple than bipolar driver.  
Unipolar driver deliver less torque (< ~40%) than  bipolar driver.  
![unipolar_ill_01](https://cloud.githubusercontent.com/assets/13471441/22584708/7f071626-e9fc-11e6-8abb-30c147f966ce.jpg)  
Bipolar stepper motors with 6 and 8 leads can be connected to unipolar driver.  
![unipolar_ill_02_edited](https://cloud.githubusercontent.com/assets/13471441/22585043/6c34ec6a-e9fe-11e6-8f01-fabce4e54b65.JPG)  

Any questions to LDmicro.GitHub@gmail.com.  