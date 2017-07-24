## Graph Structure

Kaleidoscope is a graph-based cellular automata. This means that it is driven by an implementation of the graph data structure, containing nodes and connections between nodes. In this case, the nodes are points on the grid, and the connections represent the cells of the cellular automata. This page should hopefully give you an idea of how(and maybe why) the `Graph` of Kaleidoscope is constructed, and what it does.

## Composition of the `Graph`

The `Graph` class in Kaleidoscope is essentially a matrix of `GraphNode`s, all of which contain a list of `GraphTuple`s describing their connections to their neighbors. Instead of using an [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix) or [adjacency list](https://en.wikipedia.org/wiki/Adjacency_list), each `GraphNode` uses a list of `GraphTuple`s to aid in retreiving only the connections relevant to itself. This way, when the `Graph` is being evaluated for growth, instead of looking through all connections each time there is a node to check, it only needs to look through connections for that node. Additionally, the `GraphTuple` contains methods and information describing the connection. The `GraphNode` class also contains methods and information describing the grid points, ranging from their color to the amount of food they have (used for growth mode).

### Default Growth Rules
 
 By default, connections grow in Kaleidoscope using the following rules:
 
* Only reproduce if a line does not touch any lines in the direction it is to reproduce.
* If there is already a line where one would be created, that line is left alone, and is not overwritten.
* A line that is able to reproduce, that line will create up to two lines at each end, each pair forming a right angle
  * If the line is a straight line, create two diagonal lines at each end, each pair forming a right angle.
  * If the line is a diagonal line, create two straight lines at each end, each pair forming a right angle.
* Lines lose one health(lifespan) per step, including the step in which they were created.
* If a line has no health(lifespan) remaining, it dies and disappears.

Most of the time, those rules will be what govern how connections reproduce, and the pattern grows. There are three additional rules for growth: mutation, depth-based coloring, and growth. Of these, mutation and depth-based coloring only change how connections pass their traits down to their children, not how they reproduce. Growth mode (which is desperately in need of a new name), is currently the only mode that changes the behaviour of connection reprodcution.  In growth mode, connections create a single child, in the direction of the node with the highest amount of food.

## Pattern Growth on the `Graph`

### The Growth Queue

The `Graph` uses an implementation of a quque to track which `GraphTuple` should reproduce when taking a step. This is to ensure that all nodes that should reproduce are able to, and do not get pre-empted by growth from a connection that grows earlier than it does within the same step.

The queue is a highly important part of the `Graph` because it is what enforces the first rule for growth in Kaleidoscope:

* Only reproduce if a line does not touch any lines in the direction it is to reproduce.

In building the queue, the `Graph` checks to ensure that the number of connections going to each `GraphNode` equals one, by calling `GraphNode.getNumberOfConnections()`. If that comes back as 1, that node is added to the queue, as it is a node containing a `GraphTuple` eligable for reproduction.

### `GraphTuple` Reproduction

After the queue has been built by `Graph.buildQueue()`, the `Graph` is ready to prompt the connections to reproduce. Iterating through the queue, the `Graph` examines each enqueued node, and creates the appropriate children `GraphTuple`s for each parent `GraphTuple`. After the queue has been emptied, each non-edge `GraphTuple` present has its lifespan decreased by its decayRate (1 by default), then is evaluated again to check and see if it is still alive. If that connection has decayed beyond 0 health/lifespan, that `GraphTuple` object "dies", and is removed, opening up space for other connections to be made.