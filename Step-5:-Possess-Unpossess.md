In versions 5.3 and above, during Unpossess you must spawn an empty AI controller using SpawnDefaultController if Pawn/Character is not controlled by anyone! Here is an example from the demo project (BP_ThirdPersonCharacter):

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/12a10fd0-b431-4507-b633-4b7fa65fa582)


![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/5cea5861-7046-4ced-9436-9be168e0b61c)

 When using Possess you don't need to call anything, everything works as default! Example from demo project (BP_ThirdPersonPlayerController):

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/c5f72c3a-502e-4a43-a3f6-c9d01acc3628)
