The QuickVR library offers a tool to easily create and manipulate the workflow of an application. The entry point, the ‘main’ of the application is defined by the __GameObject__ containing the __QuickBaseGameManager__ component. Its purpose is to initialize and configure the application and it automatically manages the logic flow between the different groups of __Stages__. 

A __Stage__ (named __QuickStage__ following the QuickVR naming convention) can be seen as each one of the steps into which we can subdivide the logic of our application. Each one of these steps can be arbitrarily complex and it is the developer’s decision and responsibility to subdivide the logic into the appropriate number of __QuickStages__. Those logic pieces are grouped together into three different main blocks, as depicted in the following figure. 

[[img/Workflow/00.jpg]]

* The __StagesPre__ contains the logic that has to be executed when the application starts, and before the main logic of the application. Here we typically want to calibrate the existing VR devices or make sure that the HMD is correctly adjusted by displaying some text on the screen, so we make sure that the participant will see the scene clearly.

* The __StagesMain__ contains the main logic of the scene, what the application has to do.

* Finally, the __StagesPost__ contains the logic that we want to execute just before closing the application. For example, here we want to save some data to the disk or to the cloud that we have acquired during the execution of the application.

Also there is an event triggered before and after the execution of these three main blocks. For example, if we want to do an action just after the StagesPre are finished, but before the StagesMain, we can do so by registering to the corresponding event.

# Built-in QuickStages

There are some QuickStages already defined in QuickVR that can be used out of the box and offers different possibilities commonly used in many of our virtual experiences, like fading in and out the scene or additively loading scenes in background. But there are also other types of QuickStages that allow the creation of conditional blocks or loops.

Next there is a list containing the most relevant __built-in QuickStages__. You can find all the implemented __QuickStages__ at __Packages > QuickVR.QuickBase > Runtime > QuickStages__. 

* [[QuickStageBase]]
* [[QuickStageHMDAdjustment]]
* [[QuickStageCalibration]]
* [[QuickStageFade]]
* [[QuickStageLoadSceneAdditive]]
* [[QuickStageGroup]]
* [[QuickStageCondition]]
* [[QuickStageLoop]] 

# Key points

The __QuickStages__ system introduced in __QuickVR__ offers a highly customizable workflow: 
* We can enable or disable stages by simply enabling or disabling its __GameObject__. 
* We can change the order of execution of a stage by simply moving the __GameObject__ on the __Hierarchy__ at the desired position. 
* There are many stages already defined. 
* we can inherit from any of the existing stages and override its behavior to adapt it to our specific needs, or create completely new stages by inheriting directly from __QuickStageBase__ which is the base stage from which any other stage inherits from.