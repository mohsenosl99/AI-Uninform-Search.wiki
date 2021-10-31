# Uninformed Search


##  Depth-first search

Depth-first search (**DFS**) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking

**Depth First Search Example**

Let's start with a simple example. We use an undirected graph with 5 vertices. (Look at this table below and follow each step)

|Step|Description|Shape|
|----|-----------|-----|
|0|Look at this example and shape.|![](![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-0.webp))|
|1|We start from vertex 0, the DFS algorithm starts by putting it in the Visited list and putting all its adjacent vertices in the stack.( adjacent vertices = {1,2,3} )|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-1.webp)|
|2|Next, we visit the element at the top of the stack i.e., 1, and go to its adjacent nodes. Since 0 has already been visited, we visit 2 instead.|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-2.webp)|
|3|Vertex 2 has an unvisited adjacent vertex in 4, so we add that to the top of the stack and visit it. ( we put vertex 4 before vertex 3 in stack)|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-3.webp)|
|4|Continue Step 3|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-4.webp)|
|5|After we visit the last element 3, it doesn't have any unvisited adjacent nodes, so we have completed the Depth First Traversal of the graph.|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-5.webp)|

For more clarification, we give an example like an animation with start to end(look at the gif below).

![DFS](https://github.com/amirkazi99/MIS-Project/blob/402547340e30aa223fe97638d73afaf8a0c78385/Depth-First-Search.gif)



## Uniform-Cost Search 

Uniform-Cost Search (**UCS**) is a variant of Dijikstra’s algorithm. Here, instead of inserting all vertices into a priority queue, we insert only source, then one by one insert when needed. In every step, we check if the item is already in priority queue (using visited array). If yes, we perform decrease key, else we insert it. 
This variant of Dijkstra is useful for infinite graphs and those graph which are too large to represent in the memory. Uniform-Cost Search is mainly used in Artificial Intelligence.


