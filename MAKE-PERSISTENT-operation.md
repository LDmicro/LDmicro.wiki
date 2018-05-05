This page caused by [LDmicro Forum - PERSISTENT function](http://cq.cx/ladder-forum.pl?action=viewthread&parent=7251&tt=1525387532)  
* How does the MAKE PERSISTENT operation work?
![default](https://user-images.githubusercontent.com/13471441/39615582-ab3419b2-4f7f-11e8-8e87-d762372ffbf1.png)  
The internal implementation of the "MAKE PERSISTENT" operation can be seen in the pseudocode in the pl file.  
Press Alt + F5 after simulation or compilation to open the pl file.  
![default](https://user-images.githubusercontent.com/13471441/39616554-b0102c1e-4f84-11e8-8559-10ff1189246d.png)  
[persistent.zip](https://github.com/LDmicro/LDmicro/files/1976837/persistent.zip)  

* Is the EEPROM variable updates only if it changes?  
Yes.  

* How is the persistent variable read back?  
The persistent variable is restored from the EEPROM to the RAM ones after reset of the MCU.  

* Is 'read -> compare -> update if different' algorithm implemented to preserve the lifetime of the EEPROM?  
Yes. See pseudocode.  

* Am I worrying too much about irrelevant things?  
Any questions welcome to the forum or LDmicroGitHub@gmail.com
