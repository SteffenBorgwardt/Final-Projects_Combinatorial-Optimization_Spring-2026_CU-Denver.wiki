# Author 
[Ari Holcombe Pomerance](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Ari-Holcombe-Pomerance), [Grace Truong](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Grace-Truong), [Baihan Liu](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Baihan-Liu)


# Abstract
The minimum cost flow problem begins with a directed graph ($G$) where each edge is assigned an upper capacity ($u$) and a cost per unit flow ($c$). Each node is assigned a value $b$ that represents it supply or demand. The objective of a minimum cost flow problem is to find a $b$-flow $f$ whose cost $c(f)$ is minimal or to show that none exists. A $b$-flow in $(G,u)$ is a flow through the system where all edges satisfy the following conditions: (1) the flow through all edges do not exceed the upper capacities, (2) and the flow through a node satisfies the source and sink labels. We know a $b$-flow exists if and only if 

$$
      \sum\limits_{e \in \delta^+(X)} u(e) \geq \sum\limits_{v\in X} b(v), \text{ for all }X \subseteq V(G).
$$

There exist many algorithms to solve the minimum cost flow problem [Korte \& Vygen 9.3--9.6].
In particular, we will be examining the network simplex algorithm, a special transformation of the simplex algorithm for linear programs.
Like the simplex algorithm, the network simplex algorithm works by taking pivot steps between basic solutions until it reaches an optimal solution.
In the network simplex algorithm, the basic solutions take the form of spanning tree solutions.
Given a minimum cost flow problem $(G, u, b, c)$, we define a spanning tree solution as a $b$-flow $f$ such that the directed graph given by $(V(G), \{e \in E(G): 0 < f(e) < u(e)\})$ contains no undirected circuit.
The pivot steps correspond to to redirecting flow along cycles in the graph to reach a different spanning tree.

We build the network simplex algorithm off the following two statements, which are proven in Korte \& Vygen 9.6.
First, every feasible instance of the minimum cost flow problem has an optimal solution which is a spanning tree solution.
Second, the basic solutions of

$$
	\biggl\\{ x \in \mathbf{R}^{E(G)}\quad : \quad 0 \leq x_e \leq u(e) \quad (e \in E(G)), \displaystyle\sum_{u:(u, v) \in E(G)} x_{uv} - \displaystyle\sum_{w:(v, w) \in E(G)} x_{vw} = b(v) \quad (v \in V(G)) \biggr\\}
$$

are precisely the spanning tree solutions of $(G, u, b, c)$.
Along with the objective function $\sum_{e \in E(G)} c(e)x_e$, which we seek to minimize, this feasible region is a linear program formulation of the minimum cost flow problem.
These statements lead directly to the formulation of the network simplex algorithm.

A spanning tree structure is a quadruple $(r,T,L,U)$, where $r$ is a root vertex, $T$ is a spanning tree, and the remaining edges are partitioned into the sets $L$ and $U$, corresponding to edges fixed at their lower bound $0$ and upper bound $u(e)$, respectively. The $b$-flow associated with such a spanning tree structure is defined by setting $f(e)=0$ for $e\in L$, $f(e)=u(e)$ for $e\in U$, and determining the values on the tree edges so that the balance constraints are satisfied. In this way, the spanning tree structure gives a combinatorial description of a candidate solution to the minimum-cost flow problem. Strongly feasible spanning tree structures impose additional strict inequalities on tree edges according to their orientation relative to the chosen root. Associated with each spanning tree structure is a potential $\pi$ such that every tree edge has reduced cost zero. This yields the optimality criterion used by the algorithm: if $c^\pi(e)\ge 0$ for all $e\in L$ and $c^\pi(e)\le 0$ for all $e\in U$, then the associated $b$-flow is optimum.

The network simplex algorithm maintains a strongly feasible spanning tree structure and iteratively improves the associated flow. If there exists an edge $e\in L$ with $c^\pi(e)<0$ or an edge $e\in U$ with $c^\pi(e)>0$, then $e$ is selected as an entering edge. The fundamental circuit $C$ of $e$ is formed by adding $e$ to the tree, creating a unique circuit consisting of $e$ together with the corresponding path in the tree. The algorithm then augments the current flow along $C$ by the maximum amount allowed by the residual capacities. As a result, some edge on the circuit reaches one of its bounds and leaves the tree, moving into $L$ or $U$, while the entering edge becomes part of the updated tree. The potential is adjusted so that it remains associated with the new spanning tree structure. Repeating this procedure produces a finite algorithm that returns an optimum solution. Thus, the network simplex algorithm provides a natural network interpretation of simplex pivots, combining spanning tree structures, reduced costs, and augmentation along fundamental circuits in a unified framework.


An issue with the simplex method in linear programming is degeneracy. This is where an algorithm would move through iterations but the objective value would not change. In the context of the Network Simplex method, degeneracy would occur when the flow we are using to augment is zero. In other words, when an edge or multiple edges in our circuit is already at its limit so our residual capacity of the circuit is zero. To prevent this infinite looping, we include the strong feasibility condition. By maintaining this condition throughout all the iterations we ensure that even if the flow does not change, the potential would. This results in our algorithm being able to terminate after finitely many iterations so we do not have to worry about degeneracy.

In addition to explaining the theory of the network simplex algorithm, we will conclude our project with a brief exploration of how the algorithm can be implemented in code.
We will specifically describe how to run an instance of network simplex using the Python package NetworkX, which provides a robust set of network analysis tools.

# Materials
Our [project folder](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/tree/44d88ff937b4741396f7c3278cf62719c864452c/Network%20Simplex%20Algorithm%20-%20Ari%2C%20Baihan%2C%20Grace) will contain our poster and relevant Python code.

# Bibliography
B. Korte, J. Vygen, Combinatorial Optimization, 6th edition, Theory and Algorithms, Springer, 2018 

NetworkX Documentation. [[URL](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.flow.network_simplex.html)]

