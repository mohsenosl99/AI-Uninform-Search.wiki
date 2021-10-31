# Uninformed Search


## DFS

Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking

### Depth First Search Example


![](https://github.com/amirkazi99/MIS-Project/blob/402547340e30aa223fe97638d73afaf8a0c78385/Depth-First-Search.gif)

Let's start with a simple example. We use an undirected graph with 5 vertices. (Look at this table below and follow each step)

|Step|Description|Shape|
|----|-----------|-----|
|0|Look at this example and shape.|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-0.webp)|
|1|We start from vertex 0, the DFS algorithm starts by putting it in the Visited list and putting all its adjacent vertices in the stack.( adjacent vertices = {1,2,3} )|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-1.webp)|
|2|We start from vertex 0, the DFS algorithm starts by putting it in the Visited list and putting all its adjacent vertices in the stack.( adjacent vertices = {1,2,3} )|![](https://github.com/mohsenosl99/AI-Uninform-Search/blob/main/DFS/Photo/graph-dfs-step-1.webp)|


