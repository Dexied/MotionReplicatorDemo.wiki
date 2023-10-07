So, let's go through the settings: 

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/99323c29-46f7-4d9d-9be9-ba810a0f3554)

* **SendMotionDataInterval** - is the time after which data packets will be sent. For example, 0.05 means that 20 packets will be sent every second. (1sec / 0.05 sec). The lower the number, the more packets will be sent and the movement will be smoother, but will increase the load on the network. If set to 0, packets will be sent every frame!

* **MinPredictionTime** - Normally it's 0. But you can specify a larger number so that the player's movement is predicted over longer distances!

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/9da0f8e3-84ca-4681-be75-b71650dc4a5e)

* **SendMovementMode** - Only **CharacterMotionReplicator** has this setting - if enabled, MovementMode will replicate. 

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/9da0f8e3-84ca-4681-be75-b71650dc4a5e)

* **SendControlRotation** - This setting is only found in PawnMotionReplicator/CharacterMotionReplicator! If enabled, ControlRotation will be replicated, to get it use the GetPredictedControlRotation function for remote clients, and for a local client use GetControlRotation!

![image](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/f62e4497-b070-4950-8404-551ff775eade)

* **CompressControlRotation** - This setting is only found in PawnMotionReplicator/CharacterMotionReplicator! If enabled, ControlRotation will shrink to uint16 and reduce the load on the network. If off, you will get more accuracy, but the load on the network will increase!

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/9da0f8e3-84ca-4681-be75-b71650dc4a5e)

* **SendLocation** - If enabled, Location will be replicated!

* **CompressLocation** - If enabled, Location will shrink to uint16 and reduce the load on the network. If off, you will get more accuracy, but the load on the network will increase! 

**IMPORTANT (CompressLocation only):** If your world coordinates are greater than 65504 or less than -65504, you must disable CompressLocation, as the number will be limited from -65504 to 65504 when compressed!

* **LocationInterpSpeed** - Used for smoothing between frames. If set to 0, it disables smoothing!

![line](https://github.com/Dexied/MotionReplicatorDemo/assets/33525453/9da0f8e3-84ca-4681-be75-b71650dc4a5e)

The rest of the settings are similar. 
