# How to Make a Screen Saver

Creating a screen saver is easy and fun:

Background knowledge:
  * Java (preferred) or C++ or some experience preferred
  * Download Processing 3
> [Download Link](https://processing.org/download/)

If you know how to make a screensaver already, steps 1-8 will show you how to make it interact with the wall.

Let’s make a screensaver!
    A good way to start making a screen saver is to figure out what you want the screensaver to do. Is it artistic? Do parts of it change? Could it be interactive? It is up to your creativity as to what it could do. Feel free to look through some of our installed designs for inspiration. This walkthrough will teach you how to make a screensaver on our platform. This bouncy screensaver is simple and fun!


1. To start, open a new tab in processing. Name it after what the program will do. In our case, let's call it “Bouncy”.


2. Declare a class for the screen saver, this is where screensaver exists. Name it “Bouncy” as well, this makes it easy to remember. Inside of it, create a constructor by making a function with the same name as the class name.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy1.png)


3. Next, open the “PanelWall” file, steps 3-6 will be in this file


4. Create an object in the “PanelWall” file using that class

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy2.png)


5. Prepare the program in the setup function as such:

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy3.png)


6. In the draw function, there are several else if statements. Add one at the end increasing the number as shown below. Inside this "else if" statement we will call any function that needs to be read for the screensaver to work. In our case let’s call the update and draw functions in the else if statement, it will say that update and draw functions don’t exist, don’t worry we will make those.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy4.png)


7. At this point, everything needed for our interface is finished. To run it press the play button up at the top left. A popup should appear. Press ‘a’ or ‘d’ to move between screen savers. Press ‘q’ to toggle between pixel 40x30 view and java view. All that is left to do is build your own screen saver. The rest of this walkthrough will teach you how to make a simple screensaver.


8. Return back to the “Bouncy” file. Simply put the point of this screensaver is to make a ball bounce as if there was gravity. But we can modify some things that make the program more interactive.


9. Let’s start by defining some useful variables:
PVector is a class we can use to define each variable with both x, y values and treat the variable as a vector.
 > To learn more about PVector visit: https://processing.org/reference/PVector.html

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy5.png)


10. Now we need to initialize these variables in the class constructor we made earlier. This is done in the constructor because every time the class bouncy is called from a main or PanelWall. The variables are initialized with some value rather than NULL or empty value.

Note about the (x,y) grid. Unlike a typical cartesian coordinate system with positive x being right and positive y being above the origin. The origin is in the top left corner of the screen. Right is still a positive x, but down below the origin is a positive y.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy5.5.png)


11. Great now that we know how the screen saver is going to start, it’s time to draw it and update changes as time passes. To do this we initialize two functions in the “Bouncy” class. We are going to call them “update” and “draw”. “draw” - is a unique function where we will place our graphics into.
> To learn more about draw visit: https://processing.org/reference/draw_.html

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy6.png)


12. In the update function, we need to address things that change such as location and velocity. To do this with PVvector we use the add functions. We add the velocity components to "location" to change the position of the ball. We also change the vertical velocity of the ball by adding gravity to it.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy7.png)


13. Now before we continue, with the update function. Let’s test our code. In order to do that we need to modify the draw function. Let’s add a background color and make a shape. To do this we set the outline and fill of the shape and then specify what shape. To make the ball we will use a circle with a diameter as diameter. These parameters can be modified for different sizes and colors. To learn more about any of these functions visit the links below:
> * Background: https://processing.org/reference/background_.html
> * Stroke: https://processing.org/reference/stroke_.html
> * StrokeWeight: https://processing.org/reference/strokeWeight_.html
> * Fill: https://processing.org/reference/fill_.html
> * Circle: https://processing.org/reference/circle_.html

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy8.png)


14. Now that our draw function is drawing, let's test out our code. Click the play button on the top left of the screen. A pop-up screen should appear, navigate through the screen savers using ‘a’ and ‘d’. The screensaver should be to the right so click 'd’ until you see it. I should look like this.
Note: The wall is made of pixels so our viewer shows the different pixel view 

[Ball Drop Code Test 1](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/PanelWall%202020-06-22%2010-44-58_Trim.mp4?raw=true)


15. Now that we have the code working, all that is left to add are surfaces for the ball to bounce off of. So let’s add the walls. Location keeps track of the center of the ball, so if we want the ball to bounce off it’s edges, we need to account for the ball’s radius. The walls are at zero and the width of the screen. So we can use an if statement with those parameters with a radius offset to keep the ball inside the screen. If the ball leaves the screen on the left or right side, the velocity of the ball will switch direction.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy9.png)


16. All that is left is the ground. The bottom of the screen is the height of the screen distance from the origin. Thus, we can say if the ball’s y position is past the height minus the radius it's at the ground and needs to bounce back up. However, we need to account for the loss of energy. We will reduce the overall velocity by 5 percent as shown in line 32. This will make the ball bounce lower after each time it hit the ground making it realistic. It is negative because the velocity changes direction as it bounces up. Feel free to mess with this parameter.

![](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/Bouncy10.png)


17. Finally, let’s test our code. We should get a ball that can bounce around and bounces lower each time.

[Finished Bouncy Ball Code Test 2](https://github.com/Madrick3/LEDWall/blob/master/Media/Workshop/PanelWall%202020-06-22%2011-09-57_Trim.mp4?raw=true)


Congratulations! You made your first screensaver for the LED wall! This is a basic program, there is a lot of room for expansion. You could make the ball change colors or maybe add a second ball or just start over and make something of your own. You know how to integrate it and test it using our interface, so get creative and make!

> Need inspiration? Visit this link to see examples of code: https://processing.org/examples/
