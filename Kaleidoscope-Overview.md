# Kaleidoscope Overview

Kaleidoscope is, at its core, a cellular automaton. Each line on the grid is a cell, following a set of rules governing how it reproduces and how long it lives.  

There are a few sets of available rules within Kaleidoscope governing line behavior, but it is currently rare to use any but the default. Those default rules are as follows:

* Only reproduce if the line does not touch any lines in the direction it is to reproduce.
* If there is already a line where one would be created, that line is left alone, and is not overwritten.
* If the line is a straight line, create two diagonal lines at each end, each pair forming a right angle.
* If the line is a diagonal line, create two straight lines at each end, each pair forming a right angle.
* Lines lose one health(lifespan) per step, including the step in which they were created.
* If a line has no health(lifespan) remaining, it dies and disappears.

During runtime, Kaleidoscope evaluates each line (represented by a `GraphTuple` in code) according to those rules. In addition to the default rules, there are currently three other sets of rules that Kaleidoscope can follow:

* [Mutation mode]()
* [Depth-Based Coloring mode]()
* [Growth mode]()

Two of these modes, mutation and depth-based coloring, follow the same rules for line reproduction as the default mode. Only growth mode changes how lines reproduce. These modes are explained in their own pages, linked to above.

## Running Kaleidoscope

When you first start Kaleidoscope, you will be prompted to enter three things: a number of rows, a number of columns, and a time in between steps(in ms). All of these numbers must be greater than or equal to one, or Kaleidoscope will open a message telling you to enter a new number. These settings will be used to initialize the `Graph` that is shown when the main window of Kaleidoscope opens, as well as setting the initial value for the `Timer` that evaluates steps on the `Graph` when run.

Using the "Resize Grid" button in the properties menu, you can change any of these initial values whenever you want. If all you're doing is changing the step time, the grid will not be reset, so you will be able to continue using whatever pattern configuration you're currently using. Of course, if all you want to do is change the amount of time between steps, you can also simply use the slider at the bottom. If you do decide to set new values for the number of rows and columns in the `Graph`, a new `Graph` will be generated, and whatever pattern you have generated will be lost.

**Important Note:** Kaleidoscope runs fairly well at lower numbers of rows and columns. However, it does begin to lag at higher numbers. Be aware of this when setting the size for the `Graph`. Optimization is being looked into, but it may be some time before Kaleidoscope performs well at larger numbers of `GraphNode`s.