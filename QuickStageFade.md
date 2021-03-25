This stage is used to _fade in_ or _fade out_ the screen. A common usage is to use a _fade in_ effect after the calibration process and before displaying the scene, so there is a smooth transition from the black screen to the scene. A _fade out_ stage is used when the application is going to close, to produce a smooth transition from the scene where the participant is, to a completelly black screen. 

The behaviour of this stage can be tweaked with the following exposed attributes:
* __Fade Time__: The time in seconds that the fade effect will take to complete. 
* __Color__: The color to fade from/to. 
* __Texture__: If you define a texture here, the result is a multiplie fade effect (_resultingColor = Color * Texture_). 
* __Fade Curve__: Defines how the fade is applied over time. By default, it is a stright line from 0 to 1.  

