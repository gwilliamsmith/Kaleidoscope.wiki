# Kaleidoscope Overview

Kaleidoscope is, at its core, a cellular automaton. Each line on the grid is a cell, following a set of rules governing how it reproduces and how long it lives.  

There are a few sets of available rules within Kaleidoscope governing line behavior, but it is currently rare to use any but the default. Those default rules are as follows:

* Each line will reproduce if there is space for it to do so.
* When a line reproduces, it will create two lines at a right angle from each other. Thus, a straight line will create two diagonal lines, and a diagonal line will create two straight lines.
* There is a turn clock governing each line, and when it is able to try and reproduce. This clock can be any positive integer but is usually set to one. This clock is the number of turns a line must wait before attempting to reproduce again. A value of one means that a line(or its children) can attempt to reproduce every turn.
* When a line reproduces that parent line passes a few values to its children. These values are color, lifespan, reproduction clock, and familyID.
* By default, line mutation is disabled. If it is enabled, when a parent line reproduces it can pass slightly different values for lifespan and color to its children. As of now, a family of lines cannot have its reproduction clock change from generation to generation, and the familyID for any given family of lines will always remain the same.

In addition, there are two rules that change how lines reproduce aside from the regular mode and mutation mode. These modes are depth-based coloring mode and food mode. 