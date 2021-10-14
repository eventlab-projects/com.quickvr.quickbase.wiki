# QuickBaseGameManager

The QuickVR library offers a tool to easily create and manipulate the workflow of our application. The _QuickBaseGameManager_ is basically the main of our application, the entry point. It subdivides the logic of the application into 3 main blocks:

The _StagesPre_ contains the logic that has to be executed when the application starts, and before the main logic of the application. Here we typically want to calibrate the existing VR devices or make sure that the HMD is correctly adjusted so the user will see the scene clearly.

The _StagesMain_ contains the main logic of the scene, what the application has to do. 

Finally, the _StagesPost_ contains the logic that we want to execute just before closing the application. For example, here we want to save some data to the disk or to the cloud that we have acquired during the execution of the application. 

Also there is an event triggered before and after the execution of these 3 main blocks, so for example, if we want to do an action just after the _StagesPre_ are finished, but before the _StagesMain_, we can do it by registering to the corresponding event. 