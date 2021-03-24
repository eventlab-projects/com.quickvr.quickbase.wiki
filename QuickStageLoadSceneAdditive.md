The purpose of this stage is to manage the scenes at runtime. It has the following attributes:

* __Scene Actions__: A list that indicates for each scene that we define, what _action_ we do want to perform. There are 5 types of actions. 
  * _Pre Load_: The scene is _preloaded_, which means that it is loaded in memory, but the content (GameObjects) are inactive. 
  * _Pre Load Async_: Asynchronous _preload_, i.e., the execution of the application proceeds while the scene is _preloaded_ in the background. 
  * _Load_: The scene is _loaded_. Contrary to _preload_, this action displays the content of the Scene once the loading process is finished. 
  * _Load Async_: Asynchronous _load_. 
  * _Unload_: Destroys all GameObjects associated with the given scene. This operation is always asynchronous. 

* __Active Scene__: Indicates the scene that is going to be the [__active__](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.SetActiveScene.html) one. Let it blank if you don't want to change the active scene. 
 