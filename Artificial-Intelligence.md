In this page, the Artificial Intelligence (AI) will be discussed in a very abstracted level, because this field of study requires a lot of concepts for a reader not familiar with programming.

# Graph

A graph is composed of vertices and edges (don't be confused with graphic, which has nothing similar). For example:

![](http://world.mathigon.org/resources/Graph_Theory/graph.png)

The vertex represent a node and the edge link these nodes. This has a infinite number of application, like networks, maps and games.

In Hex each hexagon is a node and the adjacency of hexagons are the links.

A graph can also have weights in edges, this is explained below with an example.

# Artificial Intelligence

A lot of AI algorithms uses graphs. Here we will use an algorithm to find the shortest path between two nodes, the Dijkstra's Algorithm.

If the graph has no weight in the edges, we consider it a weight of 1 in each edge. The result of the shortest path will be the lesser number of nodes possible to reach to make the path. But in a graph with weights, the shortest path is possible not to be that same path. For example:

![](https://qph.ec.quoracdn.net/main-qimg-d5e6840601c403b754a47ff1ae966de2)

The Dijkstra's Algorithm starts giving a supposed effort to reach each of the nodes in the graph, the source (where we start) will be 0, because we are already there, the rest is 0, because we have not yet visited them and don't even know if is possible to reach it.

The next state is to analyze each of the nodes linked to the source. We calculate the effort to reach each one, which will be the effort to reach the source (current 0) plus the edge's weight linked to the node, if this effort is lesser than the current supposed effort (which is infinite), we substitute the new effort. We now mark the source as visited, so we don't go through this state for the same node again.

This process is repeated for the next node with lesser effort. At the end, we will have the desired node with the lesser sum of links weight possible, and also the path if the algorithm keeps saving a list of previous nodes visited.

The gif below can illustrate this process very well:

![](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

Note that node with number 4 is not visited, this happen because we already finished the search with an effort of 20 to reach the destiny, as the vertex 4 has a effort of 20, it doesn't matter how weight will be need to reach the destiny from 4, is certainly equal or greater than 20 (which would be 26).

## AI in Hex

The AI use this algorithm to "think" what will be his next move.

The game's objective is to make a path that connect each opposite side, so each move must make this reduce path. By choosing the position to play that better reduce the distance, the better will be the move.

To be able to calculate a path we must first create borders like in the image below:

![](https://github.com/luanorlandi/Hex/blob/master/wiki/borderBlue.png)
![](https://github.com/luanorlandi/Hex/blob/master/wiki/borderRed.png)

The border doesn't need to visible to the player. The path should connect any hexagon from a side to another.

The graph for the blue player weight will be determined like this:

* 1 - from a WHITE hexagon to a WHITE hexagon
* 0 - from a WHITE hexagon to a BLUE hexagon
* 0 - from a BLUE hexagon to a WHITE hexagon
* 0 - from a BLUE hexagon to a BLUE hexagon
* infinite - from a BLUE hexagon to a RED hexagon
* infinite - from a RED hexagon to a BLUE hexagon
* infinite - from a RED hexagon to a RED hexagon
* infinite - from a RED hexagon to a WHITE hexagon
* infinite - from a WHITE hexagon to a RED hexagon

The same should be for the red player.

With the graph built, we can execute Dijkstra and determinate the best path.

## Heuristics

Now that we have the shortest path to link both sides, we know all the hexagons that the AI can play that would complete the path. But now there is another problem to solve: which one of these hexagons the AI should play? For this come the heuristics.

An heuristic is an approach solve something, but doesn't guarantee to be optimal. For example, one can be playing in positions close to the center.

When we try to make a path close to a border, it can be easily blocked. So making moves close to the center seems a good way to play, but (later in the game) can also result in bad moves.

In [Hex](https://github.com/luanorlandi/Hex) the AI use this heuristic along with others. This heuristic lose importance for the AI while the game advance, avoiding bad moves later, but can still not be optimal (or any of the other heuristics applied).

***
The heuristics in any game AI is often what makes then looks... "intelligence", and not the AI algorithm chosen (like Dijkstra).
***

# Game Theory

