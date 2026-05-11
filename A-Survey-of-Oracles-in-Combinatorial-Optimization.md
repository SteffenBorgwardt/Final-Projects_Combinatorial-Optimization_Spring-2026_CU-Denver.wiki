Authors: [Amanda Ward](https://github.com/SteffenBodrgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Amanda-Ward), [Michael Boyce](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Michael-Boyce)

## Abstract

Combinatorial optimization problems are hard! Many can be formulated as independence systems. An independence system $(E,\mathcal{F})$ is specified by a ground set E and a collection $\mathcal{F}$ of subsets $\mathcal{F}\subseteq E$ which satisfy a given criterion for independence; such sets are the independent sets associated with our independence system.

In general, we likely do not have a full description of the independent sets. An oracle for a given independence system is an algorithm which, given some $F\subseteq 2^E$, is able to verify whether $F$ possesses a particular property, without needing any additional knowledge of the structure of $\mathcal{F}$. There are two standard kinds of oracles: the independence oracle and the basis superset oracle. An independence oracle is an algorithm that determines whether a subset of the ground set is an independent set. The basis superset oracle determines whether an input set is a basis (an inclusion-wise maximal independent set). In the context of matroids, these two oracles are polynomially equivalent, but for the broader class of problems involving independence systems, this is not necessarily the case. By polynomially equivalent, we mean that the result of one oracle can be obtained from polynomially many calls of the other oracle. Additionally, for matroids, these oracles are equivalent to the rank oracle and closure oracle (which returns the rank and closure of a given subset, respectively). 

We compare oracles for several well-known combinatorial optimization problems, such as the traveling salesman problem, the shortest path problem, the minimum spanning tree problem, and the knapsack problem. Given a network, the traveling salesman problem is to find a minimum cost Hamiltonian cycle. The shortest path problem is to find the shortest path in a graph. The knapsack problem has a different flavor: given a set of $n$ objects with weights, values, and a weight limit, find a subset with the most value below the weight limit. For each of these problems, the mentioned oracles are not always polynomially equivalent. We examine multiple oracles for each optimization problem and analyze the complexity of each one, compared to the complexity of the problem itself.


## Materials
Our project poster can be found [here](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/tree/main/A%20Survey%20of%20Oracles%20in%20Combinatorial%20Optimization%20%E2%80%90%20Amanda%2C%20Michael)!

## References
B. Korte, J. Vygen, Combinatorial Optimization, 6th edition, Theory and Algorithms, Springer, 2018

Hausmann, D.; Korte, B. (1981), "Algorithmic versus axiomatic definitions of matroids", Mathematical programming at Oberwolfach (Proc. Conf., Math. Forschungsinstitut, Oberwolfach, 1979), Mathematical Programming Studies, vol. 14, pp. 98–111
