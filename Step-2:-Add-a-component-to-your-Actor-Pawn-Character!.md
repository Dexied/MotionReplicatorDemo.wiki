There are three components in total:

1. **MotionReplicatorComponent** - base component that can replicate: Location, Rotation, Scale, Linear velocity, Angular velocity! You can use it to replicate the movement of physical objects and any other Actor!

2. **PawnMotionReplicator** - **Deprecated in version 5.3 and higher! Use MotionReplicatorComponent!** This component is inherited from MotionReplicator, only additionally it replicates ControlRotation, which you can use as AimRotation (AimOffset). Remember that the data is not replicated to the local player, so for the local player you should just get ControlRotation, and for other players you should use GetPredictedControlRotation. Here's an example:

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/e221ba8d-d0e7-48ce-b1dc-ddbc8bde4145)

3. **CharacterMotionReplicator** - **Deprecated in version 5.3 and higher! Use MotionReplicatorComponent!** This component inherits from PawnMotionReplicator and additionally replicates MovementMode, which is required for Character to work properly! For Character, always use it. 

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/2f48017e-f83a-4fea-ba12-f1d855e6b23b)

**IMPORTANT:** You must disable ReplicateMovement in any Actor in which you use MotionReplicatorComponent/PawnMotionReplicator/CharacterMotionReplicator components!

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/6ac040b6-da33-45ba-94a4-e669c74d2de4)

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/2f48017e-f83a-4fea-ba12-f1d855e6b23b)

So let's move on to adding the component and other customizations!

In this example, I will be adding a **CharacterMotionReplicator** to my **Character**

1. Open your **Character** and add the **CharacterMotionReplicator** component

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/87b1d117-27f4-4241-8ea5-87369bbbc4b1)

2. Now go to **ClassDefaults** and perform the following steps:

* disable ReplicateMovement 
* enable Replicates

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/194708d4-7088-4806-abc9-c228a85a76e6)

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/6e20b0eb-115e-4555-9895-bee92f251aa6)

3. Click on **CharacterMotionReplicator** and on the right side of the **Details** panel you can adjust the component's settings!

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/605f2ffb-a89c-40af-9457-09ec337ce8c0)

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/2b81d254-6b12-4e6a-8b2a-f65f3c7d26b0)


![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/2f48017e-f83a-4fea-ba12-f1d855e6b23b)
