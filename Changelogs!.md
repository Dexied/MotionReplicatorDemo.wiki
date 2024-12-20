# Changelog 20.12.2024

* Added ability to select axes for replication!

![image](https://github.com/user-attachments/assets/ccfcad4a-0314-4057-84b2-ec6ec89bf7e2)

* If you disable all axes, replication will be turned off

![image](https://github.com/user-attachments/assets/1e32fae6-a8ae-43f2-a0d9-093301975225)

* Added description of some settings!

![image](https://github.com/user-attachments/assets/fe397099-b67b-41f0-bfe1-30ffe0a1b4f1)


***
***

# Changelog 19.12.2024

Added async physics support! 

It is now possible to apply different values in a async physics tick! It can be used only if bTickPhysicAsync in Project Settings Enabled! Usually used for simulated physics actors!

![image](https://github.com/user-attachments/assets/420bafc9-f724-455f-9d52-6a816939aebc)


Be sure to include the async physics tick in Actor and call the CallPhysicsTick function:

![image](https://github.com/user-attachments/assets/3b1d76ce-ce9a-4fab-a97d-39845b9a1df7)

***

Added “AdditionalPredictionMultiplier” setting - you need this value to show the result a little further away than it actually is! 

![image](https://github.com/user-attachments/assets/4d9de74e-e98c-49cf-a624-7aa2357534ed)

***

When you change controllers in Pawn/Character, replication is now re-enabled with the new owner! It also does this with Delegate (it used to be called on a tick and put a load on the CPU)! 

***

The problem with pushing physical objects is still there, but I found a small solution to help you out! 
Here is an example of how a client player can push objects that the server owns:

![image](https://github.com/user-attachments/assets/9bb4e533-b2b1-417e-9d39-62a76c0e0a8b)

![image](https://github.com/user-attachments/assets/90328d50-a856-4558-b7b4-c3b49907292f)


Also the plugin has been optimized and other issues have been fixed!

***
