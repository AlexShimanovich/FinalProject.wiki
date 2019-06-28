# Directed graph separator DIARY

## Kick-off meeting, Semester A

### Date 4/9/2018

Discussed with Dr Hassin the projects topic, mainly the importance of research in graph separator algorithms, shared experience from previous projects and their results.
Dr Hassin explained the main vectors of the research in this field and gave general road-map for our project research and development.

## Algorithm review

### Date 4/11/2018

After reading the related research [paper](http://www.wisdom.weizmann.ac.il/~feige/Microsoft0407/fpt.pdf) that suggested a possible mathematical basis for our problem. As it present a mathematical proof based on which we can design an algorithm that will solve the main problem presented in this project. We reviewed it with Dr Hassin and began construction of a pseudo code for an algorithm that will be implemented by me.
We discussed the various parts of the future algorithm and explained how and why it should work. 

## Third meeting

### Date 3/12/2018

Ive presented various libraries that can help me during the algorithm implementation, mainly those that implement the BFS and Edmund-Karp (Min-cut/Max-Flow), we reviewed them with Dr Hassin in order to find those that should suit us best. In order to be sure I needed to stress test those libraries to see if they really suit our needs in terms of efficiency.
Now we begin to see the skeleton of the algorithm.

## Fourth meeting

### Date 17/12/2018

We went over the random graph creation algorithm Ive made, including writing graph to txt file and reading graph from txt file. This is needed for testing our algorithms. Made a bit of modifications for the random graph parameters in order to make the random graph balanced enough for real scenarios and our testing needs.
We ran a bit testing and confirmed the time complexity is good.
Dr Hassin instructed to modify the min cut max flow algorithm to work with DFS instead of BFS and to compare times.

## Fifth meeting

### Date 31/12/2018

We reviewed the results of DFS based Ford-Fulkerson run and had to dismiss this option since the trivial recursive implementation of DFS throws out of bounds exceptions for large graphs and its modification to work around that issue creates something in the middle between DFS and BFS and hence runtime efficiency gains are insignificant.
We decided to continue with current BFS based solution.
Next step is to modifiy the input graph in order to use min cut/max flow to find the cut not in edges but in nodes.
We discussed how it will be made possible: each node will be turned into two nodes with an edge of min capacity between them. All other edges will be max capacity this is made so the edge cut will fall into between those nodes. 
For instance node number 5 will be turned into node number 5x2 and node 5x2+1. 
So if the edge between them is found as part of cut we know that node num 5 is the cut node.

## 6th meeting

### Date 14/1/2019

We discussed the algorithm flow itself: Choosing W initial sizes, selecting W from the graph, separating it into A and B and making sure they are balanced enough. 
We want to avoid cases where A or B are bigger than 0.75 of W size.
Since we should stick to the mathematical proof presented at the beginning if we want to enjoy the efficient run-time of the algorithm.
Then comes the part of connecting A to a source node and B to a target node with max capacity edges and running our min cut / max flow algorithm on the modified graph.
We went over the iteration amounts needed for each step and the condition we consider when to stop the algorithm, in other words when we found sufficiently balanced cut.

## 7th meeting

### Date 28/1/2019

We talked about how the whole algorithm is build from its different parts, combining the graph modification (that allows to get cut in nodes) with the algorithm and what could be problematic or act as a bottleneck.
We checked the theoretical part again to understand how those random chosen group of nodes W will eventually with good probability provide us with the balanced cut if it exists in the graph. Based on the mathematical foundation.

## 8th meeting

### Date 4/2/2019

I provided some basic run time results for the algorithm, we reviewed them and discussed various graphs variants that can be used as more thorough test examples, those include a grid graph, a choke point graph, a circle graph. We discussed again the final destination of this part of the project, having a black box that on receiving a txt file containing a graph and calling a function we will get a result: the separator in edges and two fairly balanced connected groups of nodes or if we want the cut in nodes so three groups of nodes.

## 9th meeting

### Date 13/2/2019

We looked at more thorough test results of our algorithm, discussed in detail the criteria of when the algorithm should return its result - we are looking for a minimal balanced separator but sometimes we need to sacrifice the size of the separator (compromise on a bigger size separator) in order to get more balance parts of strongly connected components from the graph, so the cut is a better one. But anyway we cannot exceed the initial requirement of each balance component is smaller than 3/4 of original graph.
We also went over important points that need to be written in the alpha report, what detail is crucial and what can be omitted.

## 10th meeting

### Date 18/2/2019

I presented a draft of the alpha report, we reviewed it together and of course Dr Hassin had some remarks, we also talked about important points for the video presentation. How to be brief but informative.

## 11th meeting, Semester B

### Date 26/3/2019

Cleaning the table, important points and requirements for concluding the first part of the project include:
More run-time results and graphs presenting them are required.
Improvements to existing algorithms include selecting multiple time the same "W" (the group of vertices selected from the graph, through them we run the max flow algorithm).
Test result on different types of graphs with more edges.
Include an algorithm finding strongly connected components that will run on both parts after we find and remove the separator from the graph.

## 12th meeting

### Date 2/4/2019

Review of scientific papers and sources for the second solution to the separator problem, a solution based on heuristic search (local search).
Discussed solutions include "Fiduccia-Mattheyses" and "Kernighan–Lin" algorithms, they are based on a default starting position and then trying to make small changes and checking if the course taken is bringing us closer to the solution.
In case the direction chosen after some steps looks like a dead end the algorithm backtracks and searches for another path. We seek to use the ideas behind them in order to create a solution for our problem. Dr Hassin gave few ideas that I should take and implement.

## 13th meeting, after Passover

### Date 7/5/2019

More focused discussion of "Kernighan–Lin" algorithm and the required modification that are needed in order to create a solution for our problem. They include:
We dont need exactly even 2 parts after separation so we can swap and also MOVE vertices.
We can start with random separator as big as half of the graph and check which vertices can we return back to the graph.
The improvement criterion we base our decision on is how many components there are when the separator vertices are removed from graph and what is the size of the biggest component.
We take steps in each direction until we get stuck and then backtrack.

## 14th meeting

### Date 28/5/2019

Fine tuning of the greedy local search algorithm, we experiment with different boundaries of initial random separator size and stopped on (number of nodes)/10 or a fixed 100, the minimum between them.
The condition of "dead end" requiring to back track is getting a SCC (strongly connected components) bigger than 2/3 of the total nodes in graph.
We will have multiple runs of this greedy algorithm, looking for the best result among them, the criterion for improvements is a balance between separator size (we want the smallest) and the size of SCCs, we dont want them to exceed some arbitrary limit.

## 15th meeting

### Date 11/6/2019

Reviewing some preliminary results of the greedy Local Search algorithm with different graph types and sizes, and the effect of switching criterions has on the run-time of the algorithm. The run-time with relation to graph size (number of nodes) but not in all graphs we find the biggest SCC + the smallest separator. 
Another difficulty we face is the problem of creating "good" graphs randomly for testing purposes, by "good" graph we mean a graph with a few SCC that are big enough so our algorithm will have something to separate.
Dr Hassin also pointed on an improvement to the algorithm of moving nodes from separator back to graph, by using similar approach as we used in previous algorithm - each graph related action checks if the current node is part of the separator, if it is we skip it and nodes that are adjacent to it. That saves us the need to modify the original graph structure (adjacency list) every time we move nodes back and forth. This implementation allowed for up to 25% run-time improvement over the many iterations we have in our algorithm.

## 16th meeting

### Date 11/6/2019

Discussion over different graphs that can serve as interesting run samples for our algorithm, beyond the usual grid graph with different size.
We know that graph separation libraries exist but they are mostly for non directed graphs, for directed graphs those libraries suggest adding reverse edges for each edge - creating artificial non directed graph and then running the libraries algorithm.
We worked on constructing directed graph examples that existing libraries fail to separate but our solution brings results. Using our algorithm with different success criteria we are able to morph almost topological (directed) graph into topological graph by removing the few circles that block the ability to sort the graph topologically. 

## 17th meeting

### Date 18/6/2019

Looking over run results and discussing various parameter and variable tuning in our algorithms that can lead to more thorough coverage and / or better run-time. Dr Hassin directed what kind of test run results I need to provide in the report and what king of tests may shed light on the algorithms work.

## 18th meeting

### Date 25/6/2019

Discussion over the structure of the projects final report, how to better articulate the work and represent it in the report, what to show in the video and what is expected from the final presentation in front of the examiners.