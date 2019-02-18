## 6th meeting

### Date 14/1/2019

We discussed the algorithm flow itself: Choosing W initial sizes, selecting W from the graph, separating it into A and B and making sure they are balanced enough. 
We want to avoid cases where A or B are bigger than 0.75 of W size.
Then comes the part of connecting A to a source node and B to a target node with max capacity edges and running our min cut / max flow algorithm on the modified graph.
We went over the iteration amounts needed for each step and the condition we consider when to stop the algorithm, in other words when we found sufficiently balanced cut.