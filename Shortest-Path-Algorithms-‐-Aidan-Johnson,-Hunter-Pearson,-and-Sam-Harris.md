Authors: [Aidan Johnson](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Aidan-Johnson), [Hunter Pearson](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Hunter-Pearson), and [Sam Harris](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Sam-Harris)

**Abstract**

Our project looks at three shortest path finding algorithms: Dijkstra's algorithm, the Bellman-Ford algorithm, and Johnson's algorithm.

Dijkstra's algorithm is an algorithm in combinatorial optimization used to find the shortest path on a graph from a given node to all other nodes. In its original implementation, Dijkstra's algorithm runs in $O(n^2)$ time. However, there are other implementations that optimize various portions of Dijkstra's algorithm, mainly node selection. In Dial's implementation of Dijkstra's algorithm, a bucket data structure is used. Instead of checking every node in every iteration of node selection, buckets allow for quicker node selection by storing nodes based on their distance from $s$ as compared to the current smallest nonpermanent distance. This results in $W+1$ buckets, where $W$ is the maximum edge weight of the graph. This allows node selection without having to scan every node. 

Further, since bucket structures store information intelligently, many operations such as adding, deleting, or selecting elements in buckets run in $O(1)$ time. These changes allows us to run Dijkstra's algorithm in $O(m+Wn)$ time. Since this is psuedopolynomial it is theoretically bad. However, Dial's implementation is very good when $W$ small, which in practice is very common. There are limitations to when Dial's implementation works. Dial's implementation relies on possible distances being easily split into buckets. For example, allowing fractional or decimal distances will greatly increase the required number of buckets and reduce the speed of the implementation. There are ways to address the issue of non-integer edge weights. By approximating edge weights to nearby integers, Dial's implementation can be used to approximate the shortest path.


Similarly to Dijkstra's, the Bellman-Ford Algorithm finds the shortest path from one vertex to all other vertices in a network. The Bellman-Ford algorithm is an example of dynamic programming. Since it utilizes dynamic programming, unlike Dijkstra's it can be used on networks with negative edge weights. Another perk of Bellman-Ford is that it can be used to detect negative cycles.

Suppose we have a network where $|V|=n$ and $|E|=m$. The algorithm begins by setting the distance label on the source node to zero and the $n-1$ other distance labels to infinity. The algorithm will then iterate $n-1$ times since the shortest path between any two nodes can have at most $n-1$ edges. Unlike the greedy approach used in Dijkstra's, in each iteration of Bellman-Ford, each edge is checked to see if it lessens the distance labels currently on each vertex. To check for negative cycles, if one more iteration to check all of the edges is performed on the network and a new shortest path is found, a negative cycle must exist.

The Bellman-Ford algorithm has a time complexity of $O(nm)$ which is slower than Dijkstra's. However, it has considered to have a simpler implementation and the advantage of being able to handle negative edge weights and detect negative cycles outweighs the additional running time. In this project, we will look at the pseudo code of the algorithm and how it leads to a time complexity of $O(nm)$. Additionally, we will show a run through of this algorithm on an example network. 

Finally, Johnson's algorithm combines Dijstra's algorithm and the Bellman-Ford algorithm to find the shortest path between all pairs of vertices in a directed graph, allowing negative distance edges but no negative cycles.  It uses Bellman-Ford to transform the original graph into one without negative distance edges, and then applies Dijkstra's algorithm to find the shortest path between all pairs of nodes in the transformed graph.  The shortest distances in the original graph are then easily recovered from the optimal solution found in the transformed graph.

The method used to transform the graph so that all edges have non-negative distances is, perhaps, the most interesting part of Johnson's algorithm. If one simply added a fixed constant to each edge length, the shortest path may change as paths with more edges have a larger distance increase than paths with shorter edges.  Johnson's algorithm instead adds a 'weighted' constant to each edge distance, where the weight is determined by the distance from a dummy node. 

The transformation begins by adding a dummy node $q$ to the original graph with edges of weight 0 added from $q$ to each existing vertex.  Bellman-Ford is then used to find a shortest path from $q$ to each vertex. Each distance $c_{uv}$ of an edge $(u,v)$ in the original graph is then transformed by letting $c'_{uv} = c_{uv}+d(q,u)- d(q,v)$.  This transformation makes each $c'_{uv} \geq 0$.  Then $q$ is removed and Dijkstra's algorithm is used to find the shortest path between each pair of vertices with the transformed nonnegative edge weights.

The algorithmic complexity of Johnson's algorithm is $O(|V|^2\log{|V|} + |V||E|)$.  When a graph is sparse, that is, $|E| = O(|V|)$, Johnson's algorithm can outperform Floyd-Warshall, which has complexity $O(|V|^3)$.


[Here is the link to our project folder](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/tree/main/Shortest%20Path%20Algorithms%20-%20Aidan%2C%20Hunter%2C%20Sam)

**Sources**
- Bernhard Korte and Jens Vygen, Combinatorial Optimization: Theory and Algorithms, 6th ed., Springer, 2018.
- MIT OpenCourseWare. 6.006 Introduction to Algorithms, Lecture 14 (Spring 2020). Massachusetts Institute of Technology.
- R.K. Ahuja, T.L. Magnanti, J. B. Orlin, Network Flows, Prentice-Hall, 1993.
- [Lecture 12 Notes (Stanford CS161)](https://stanford-cs161.github.io/winter2022/assets/files/lecture12-notes.pdf)