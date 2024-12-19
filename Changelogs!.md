# Changelog 19.12.2024:

Added async physics support! 

It is now possible to apply different values in a async physics tick:

![image](https://github.com/user-attachments/assets/420bafc9-f724-455f-9d52-6a816939aebc)


Be sure to include the async physics tick in Actor and call the CallPhysicsTick function:

![image](https://github.com/user-attachments/assets/3b1d76ce-ce9a-4fab-a97d-39845b9a1df7)

***

Added “AdditionalPredictionMultiplier” setting - you need this value to show the result a little further away than it actually is! 

![image](https://github.com/user-attachments/assets/4d9de74e-e98c-49cf-a624-7aa2357534ed)

***

When you change controllers in Pawn/Character, replication is now re-enabled with the new owner! It also does this with Delegate (it used to be called on a tick and put a load on the CPU)! 

***

![image](https://github.com/user-attachments/assets/1cf1f4a1-8771-4d93-8dfe-624e8d4cc1ff)

![image](https://github.com/user-attachments/assets/68781e13-64ac-4302-bd0c-6393f0663870)



***
