## What the Mouse Does in Kaleidoscope

The mouse has a few important functions mapped to it in Kaleidoscope. Aside from standard, expected mouse operations, the mouse is used to create lines on the grid, zoom in, and move the grid around the screen.

##

### Creating New Grid Lines

Using the mouse is how users will place new lines on the grid. Left-clicking on any node will highlight it and the nodes adjacent to it, in up to a 3x3 square of nodes dependant on where the selected node is. The highlighted adjacent nodes are the nodes to which lines can be created, with the initially selected node as the origin. Once a user has clicked on an initial node, clicking anywhere besides a highlighted adjacent node will cancel the line creation, allowing the user to select another node to try again.

##

### The Right-Click Menu

Much like most other applications, Kaleidoscope contains a right-click menu that contains a number of useful operations.

At the moment, the current operations are:

*  Step the grid forward
*  Run grid steps on a loop
*  Display the average color of all the lines on the grid, excluding edges
*  Connect to a database (used to gather statistics on line information) 