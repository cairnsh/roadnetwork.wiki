`RoadModel` keeps track of the minimal distances between components in a slow way, by comparing each new line to each old line.

`RoadModel.connect(p0, p1)` takes two points and finds the shortest collection of segments that will connect the two points together in the model, possibly via some components. Then it adds those lines and combines the components that are connected by those lines. This is probably where the statistics gathering methods should go.

**Note: This function actually does write out the lengths of the shortest paths to a file, ``len.dat``**

**To implement:** `SingleComponentRoadModel` could be a model where we take one point and connect it to the existing network, and there's only ever one component.

`SingleComponentRoadModel.connect(p0)` could take one point and finds the shortest line connecting it to the network.
This would be easier to get statistics for, since we only have to deal with one line at a time, and we don't have to worry about statistics for the lines connecting components together.
It feels like this should be basically the same as the other model, but is there a way to check that? A coupling?