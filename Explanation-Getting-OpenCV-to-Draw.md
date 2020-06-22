# Using OpenCV with Python to Draw in Processing with Java
## The basic process of using OpenCV to manipulate shapes that you want to draw
### In This Section: [Explanation](https://github.com/Madrick3/LEDWall/wiki/Explanation-Getting-OpenCV-to-Draw) || [Example](https://github.com/Madrick3/LEDWall/wiki/Example-Getting-OpenCV-to-Draw)

***
### Introduction
![](https://github.com/Madrick3/LEDWall/blob/liz/Graphics/new-visual_47406645.png)
This section will go over the basic process of writing a program to get the OpenCV to gather information and send it through the socket for Processing to draw. In the example tab, there is a walk through tutorial of drawing an ellipse at the position of a tracked face.

***
### What This Is

When creating interactions on the wall that require a person, you must be able to communicate between programs with the desired data. To do this you must be able to track a person or their body part you wish to use for your data. Read more about this in the OpenCV section of the Wiki. After you have located and begin to track the body part you desire, you must be able to obtain data from the track and format it correctly. Different shapes require different inputs, read more in the Drawing Shapes section. Once you figure out the requirements of the shape you desire to draw with the tracked information, you must send the data through functions that will format it correctly to be sent through the web socket to the Java. There are already functions written in the code that will make writing and drawing simpler and shorter that can be used with some simple imports. 