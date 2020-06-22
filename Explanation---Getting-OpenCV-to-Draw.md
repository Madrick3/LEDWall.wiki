# Using OpenCV with Python to Draw in Processing with Java
## The basic process of using OpenCV to manipulate shapes that you want to draw


![](https://github.com/Madrick3/LEDWall/blob/liz/Graphics/new-visual_47406645.png)
This section will go over the basic process of writing a program to get the OpenCV to gather information and send it through the socket for Processing to draw. This will walk you through a basic example of drawing an ellipse at the position of a tracked face.


***
### Importing the Necessary Libraries

First we must import the needed libraries from this repository to preform the tasks specific to displaying on the LED Wall and tracking using OpenCV. We will import PanelWall with all the functions for settings and basic functions to set up drawing shapes. We will also import the desired method of tracking from the LEDwallCV library 

`import PanelWall`

`from LEDwallCV.track_face import ellipse_face as face`

***
### Using Imported CV Data and Writing a Function to Draw

Now, we will create a function to draw what we want using the data we want from the person tracking. Here we will draw an ellipse using the data gather from tracking.

`def drawEllipse():`

We will indicate that we want to start the wall.

`    myWall.start()`

From our OpenCV library we will call the function to track a face

`    face.findFaceEllipse()`

We will import the data from the face we tracked

`    ellipse_info = face.coordinates.ellipse_list`

We will use the data we found from tracking to run the function from PanelWall to draw an ellipse

`    myWall.ellipse(ellipse_info[0], ellipse_info[1], ellipse_info[2], ellipse_info[3])` 

We will end the PanelWall

`    myWall.end()`


***
### Writing the Main Function

Next we create our main function to run the function we've written.

`if __name__ == '__main__':`

`    myWall = PanelWall.PanelWall(debug = True, builtInApp = False)`

Set the settings to default.

`    myWall.defaultSettings()`

`    myWall.FrameCount = True`

`    myWall.synchronize = True `

Run the Panel Wall

`    myWall.run()`

Run the function we've written to draw the ellipse

`    drawEllipse()`

This will loop until the program is stopped.