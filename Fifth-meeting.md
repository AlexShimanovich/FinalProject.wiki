## Fifth meeting

### Date 31/12/2018

We reviewed the results of DFS based Ford-Fulkerson run and had to dismiss this option since the trivial recursive implementation of DFS throws out of bounds exceptions for large graphs and its modification to work around that issue creates something in the middle between DFS and BFS and hence runtime efficiency gains are insignificant.
We decided to continue with current BFS based solution.
Next step is to modifiy the input graph in order to use min cut/max flow to find the cut not in edges but in nodes.
We discussed how it will be made possible: each node will be turned into two nodes with an edge of min capacity between them. All other edges will be max capacity this is made so the edge cut will fall into between those nodes. 
For instance node number 5 will be turned into node number 5*2 and node 5*2+1. 
So if the edge between them is found as part of cut we know that node num 5 is the cut node.