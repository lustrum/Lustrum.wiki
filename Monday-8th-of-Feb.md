Well, a lesson learned, don't leave your github wiki open when you disconnect from the internet or the entire entry will be lost. 

Last night I delved more into the Android studio learning curve, this time I learned about the different states of the application and how a device handles the dynamic information, so the information input into a text field.

To do this I created an application that allowed the user to input something into a random text field. I then rotated the emulators screen, when I did this, the application lost the information, the reason for this was because when you rotate your screen the device actually terminates the application and recreates it in the rotated screen format.

In order to sort this I had to override some of the methods in the class. 

I will be implementing this in the application. 