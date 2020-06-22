# Making the Python and Java Communicate
## In order to execute commands in both Python and Processing at the same we must use a web socket to convert data

### How Our Program Runs
We use a web socket to send the data collected in the Python to Processing which is written in Java. Drawing shapes in Processing requires certain parameters and the Python helps to filter the data and run functions that format the data that will be sent through the socket so that the Java can draw the appropriate shapes. 
![](https://github.com/Madrick3/LEDWall/blob/liz/Graphics/my-visual_47404889.png)

### Looking at the Code
In the PanelWall code, we find some functions that help us control the Processing environment and the data being sent. 
When we look at the function to send the string to the Processing: 
`def addMessage(self):`

We see how the data must be manipulated to be able to be sent through the web socket.

`toSend = bytes(self._message, encoding='utf8')`

Then we are able to send the data through the socket to be read by the Java in Processing.

`if(self.PRINT_DEBUG):`

`print("Server Sending: ", toSend)`

`self._javaClient.send(toSend)`