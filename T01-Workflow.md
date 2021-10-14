In this tutorial we will take a first approach to the tool that _QuickVR_ offers to manage the logic workflow of a VR application. See the sections [[QuickBaseGameManager]] and [[QuickStages]] for further details. 

# QuickBaseGameManager

The QuickVR library offers a tool to easily create and manipulate the workflow of our application. The _QuickBaseGameManager_ is basically the main of our application, the entry point. It subdivides the logic of the application into 3 main blocks:

The _StagesPre_ contains the logic that has to be executed when the application starts, and before the main logic of the application. Here we typically want to calibrate the existing VR devices or make sure that the HMD is correctly adjusted so the user will see the scene clearly.

The _StagesMain_ contains the main logic of the scene, what the application has to do. 

Finally, the _StagesPost_ contains the logic that we want to execute just before closing the application. For example, here we want to save some data to the disk or to the cloud that we have acquired during the execution of the application. 

Also there is an event triggered before and after the execution of these 3 main blocks, so for example, if we want to do an action just after the _StagesPre_ are finished, but before the _StagesMain_, we can do it by registering to the corresponding event. 

So let’s try it out. Create a new _GameObject_ on your scene and name it _GameManager_. Add the component _QuickBaseGameManager_. Press play, put on your HMD and follow the instructions appearing on the screen. Once the calibration process is finished, you will appear on the scene, but this time you are already calibrated. 

[[img/01_Workflow/00.png]]

# QuickStages

We have seen previously that the logic of an application is subdivided into 3 main blocks: _StagesPre_, _StagesMain_ and _StagesPost_. But what is exactly a _Stage_? A _Stage_ (named _QuickStage_ following the QuickVR naming convention) can be seen as each one of the steps into we can subdivide the logic of our application. Each one of this step can be arbitrary complex and is the decision and responsibility of the programmer to subdivide the logic into the appropriate number of _QuickStages_.
 
So let’s see a practical example. If you expand the _GameManager_ object you will see that the following structure has been automatically created:

[[img/01_Workflow/00a.png]]

The GameObject _`__StagesPre__`_ is composed by the following stages:

* __HMDAdjustment:__ Some text is displayed in order to verify that the HMD is correctly adjusted. 
* __Calibration:__ The VR devices are calibrated taking the current direction that the participant is looking at as the forward vector reference. 
* __FadeIn:__ The scene is faded-in gradually. 

Next the stages on _`__StagesMain__`_ are executed. By default there is only one stage:

* __DeleteMe:__ This is a dummy stage with no specific logic and that never ends. As the name indicates, you want to delete this _GameObject_ and replace it with the _QuickStages_ defining the main logic of your application. 

Finally, the stages on _`__StagesPost__`_ are executed when the game is going to close. This happens when you press the _Esc_ key or you manually call the _Finish_ function in _QuickBaseGameManager_. By default it contains a single stage:

* __FadeOut:__ The scene is gradually faded-out. 

The _QuickBaseGameManager_ and _QuickStages_ approach offers us a highly customizable workflow: 
* We can enable or disable stages by simply enabling or disabling the GameObject containing this stage. 
* We can change the order of execution of a stage by simply moving the GameObject on the Hierarchy at the corresponding desired position. 
* There are many stages already defined, like the ones used for the calibration, producing a fade of the screen, saving data, but also other types of stages that allows us to emulate an if or a loop. 
* We can easily create our own _QuickStages_ by inheriting from an already defined _QuickStage_ if we want to customize its behavior, or from _QuickStageBase_. In fact, all the stages inherit at some point from _QuickStageBase_. 

There are 3 main functions that we have to take into consideration when creating a new _QuickStage_:

* __Init:__ This function is called when the stage starts its execution. You want to set here any logic that is executed one time, when the stage starts. 
* __CoUpdate:__ This is the main [coroutine](https://docs.unity3d.com/Manual/Coroutines.html) that you want to override and here is where you usually want to set the logic of this specific stage. When _CoUpdate_ ends, the next function _Finish_ is automatically called. As _QuickStageBase_ inherits from _MonoBehaviour_, you can also control the logic of the stage in the _Update_, _LateUpdate_, _FixedUpdate_…But in this case, you are responsible of calling the function _Finish_ when the logic of this stage is over, otherwise the control flow will remain on this stage. 
* __Finish:__ This function is called when the stage finishes. This process is automatically done when CoUpdate ends, or called manually as explained previously. It basically ends the current stage and passes the flow control to the next stage in the hierarchy. 

# Creating a new QuickStage

Let’s see a step by step example by adding something to do on _`__StagesMain__`_. Imagine that the logic of our application is as follows: _“Wait for 3 seconds and then spawn a cube”_. 

So first of all, replace the _DeleteMe GameObject_ in _`__StagesMain__`_ by a new _GameObject_ and name it _SpawnCube_.

[[img/01_Workflow/01.png]]

Now add a new script component and name it _StageSpawnCube_. This will be a subclass of _QuickStageBase_.  

[[img/01_Workflow/02.png]]

Set the attribute _MaxTimeOut_ of this stage to _-1_. This will produce this stage to never end until we press _Esc_. At this point, your hierarchy should look like this:

[[img/01_Workflow/03.png]]

Now let’s implement the logic of this stage. We want to “wait for 3 seconds and then spawn a cube”. So override the coroutine _CoUpdate_ of _QuickStageBase_ as follows. 

[[img/01_Workflow/04.png]]

Press play and you will see that the logic is executed correctly and a cube is spawned, after waiting for 3 seconds. 

# Creating a Loop using QuickStages

Now suppose that you want to repeat this stage 5 times. Of course you could do a _for loop_ in order to spawn 5 cubes, but let’s do it using stages, just to show the power of what can you do with this. 

First of all, create two new public variables, one called _`_spawnCenter`_ which will be a _Transform_, and another one called _`_spawnRadius`_ of _float_ type. 

[[img/01_Workflow/04a.png]]

Back on the scene hierarchy, create a new child _GameObject_ of _SpawnCube_. Name it _SpawnCenter_ and drag it to the new _Spawn Center_ field that has appeared in the component _StageSpawnCube_. 

[[img/01_Workflow/05.png]]

Move the SpawnCenter object to (0, 1.5, 1). 

[[img/01_Workflow/06.png]]

Now modify the script, so the cube spawned appears in a random position inside a sphere with center at _`_spawnCenter`_ and radius _`_spawnRadius`_. 

[[img/01_Workflow/07.png]]

Now on the scene hierarchy, create a new child object of _`__StagesMain__`_. Name it _Loop_ and add the component _QuickStageLoop_ on it. Set the _Num Iterations_ field to 5 and the _Max Time Out_ field to -1. Finally, move the object _SpawnCube_ to be child of _Loop_. 

[[img/01_Workflow/08.png]]

Before pressing play, go to the _SpawnCube_ stage and set the _Max Time Out_ field back to 0, or it will never end and the loop will get stuck on this stage. 

[[img/01_Workflow/08a.png]]

Now press play and you will see that the logic of SpawnCube is repeated 5 times. 

# Creating an if else block using QuickStages

_QuickStages_ can be also used to create an _if else_ block. We will extend the example by adding a stage that will control if we spawn cubes or spheres depending on an attribute of that class. Create a new _C# Script_ and name it _StageCheckIsCube_. Open this new script and make it a subclass of _QuickStageCondition_. In this case, it is mandatory to offer an implementation of the abstract member _Condition_. So do it as follows:

[[img/01_Workflow/11.png]]

On the scene hierarchy, create a new child of _Loop_ and Name it _CheckIsCube_. Add the previously created component _StageCheckIsCube_. You will see that two childs are automatically created, named _`__IF__`_ and _`__ELSE__`_. As you may guess, on the _`__IF__`_ branch we will set all the stages to be executed if the condition defined at _StageCheckIsCube_ is true. On the contrary, the stages on the _`__ELSE__`_ branch will be executed. 

So move the object _SpawnCube_ into the _`__IF__`_ branch. Now we will create a new stage to have something to do in the _`__ELSE__`_ case. Following the same process that has been described before, create a new _QuickStage_ that spawns a sphere instead of a cube. Add this component in a new child of the _`__ELSE__`_ object and name it _SpawnSphere_. The final hierarchy structure should look like this:

[[img/01_Workflow/12.png]]

Now press play. You'll see that nothing has changed. This is because the attribute _Spawn Cubes_ of _CheckIsCube_ is initialized to true by default, and the _`__IF__`_ branch is executed. Change the value of _Spawn Cubes_ on the inspector and press play again to test the other branch. 

If you have followed the steps correctly, now it should spawn spheres instead of cubes. 