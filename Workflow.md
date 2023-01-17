The QuickVR library offers a tool to easily create and manipulate the workflow of an application. The entry point, the ‘main’ of the application is defined by the __GameObject__ containing the __QuickBaseGameManager__ component. Its purpose is to initialize and configure the application and it automatically manages the logic flow between the different groups of __Stages__. 

A __Stage__ (named __QuickStage__ following the QuickVR naming convention) can be seen as each one of the steps into which we can subdivide the logic of our application. Each one of these steps can be arbitrarily complex and it is the developer’s decision and responsibility to subdivide the logic into the appropriate number of __QuickStages__. Those logic pieces are grouped together into three different main blocks, as depicted in the following figure. 

[[img/Workflow/00.jpg]]

# QuickBaseGameManager

The QuickVR library offers a tool to easily create and manipulate the workflow of our application. The _QuickBaseGameManager_ is basically the main of our application, the entry point. It subdivides the logic of the application into 3 main blocks:

The _StagesPre_ contains the logic that has to be executed when the application starts, and before the main logic of the application. Here we typically want to calibrate the existing VR devices or make sure that the HMD is correctly adjusted so the user will see the scene clearly.

The _StagesMain_ contains the main logic of the scene, what the application has to do. 

Finally, the _StagesPost_ contains the logic that we want to execute just before closing the application. For example, here we want to save some data to the disk or to the cloud that we have acquired during the execution of the application. 

Also there is an event triggered before and after the execution of these 3 main blocks, so for example, if we want to do an action just after the _StagesPre_ are finished, but before the _StagesMain_, we can do it by registering to the corresponding event.

# QuickStages

A _Stage_ (named _QuickStage_ following the QuickVR naming convention) can be seen as each one of the steps into we can subdivide the logic of our application. Each one of this step can be arbitrary complex and is the decision and responsibility of the programmer to subdivide the logic into the appropriate number of _QuickStages_. 

This is the list of _QuickStages_ already defined and ready to use with _QuickVR_:

* [[QuickStageBase]]
* [[QuickStageHMDAdjustment]]
* [[QuickStageCalibration]]
* [[QuickStageFade]]
* [[QuickStageLoadSceneAdditive]]
* [[QuickStageGroup]]
* [[QuickStageCondition]]
* [[QuickStageLoop]] 

# Key points

The _QuickBaseGameManager_ and _QuickStages_ approach offers us a highly customizable workflow: 
* We can enable or disable stages by simply enabling or disabling the GameObject containing this stage. 
* We can change the order of execution of a stage by simply moving the GameObject on the Hierarchy at the corresponding desired position. 
* There are many stages already defined, like the ones used for the calibration, producing a fade of the screen, saving data, but also other types of stages that allows us to emulate an if or a loop. 
* We can easily create our own _QuickStages_ by inheriting from an already defined _QuickStage_ if we want to customize its behavior, or from _[[QuickStageBase]]_, which is the base class of any _QuickStage_.