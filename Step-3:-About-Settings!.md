So, let's go through the settings: 

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/99323c29-46f7-4d9d-9be9-ba810a0f3554)

* **SendMotionDataInterval** - is the time after which data packets will be sent. For example, 0.05 means that 20 packets will be sent every second. (1sec / 0.05 sec). The lower the number, the more packets will be sent and the movement will be smoother, but will increase the load on the network. If set to 0, packets will be sent every frame!

* **MinPredictionTime** - Normally it's 0. But you can specify a larger number so that the player's movement is predicted over longer distances!

* **SendMovementMode** - Only **CharacterMotionReplicator** has this setting - if enabled, MovementMode will replicate. 

* **
65504