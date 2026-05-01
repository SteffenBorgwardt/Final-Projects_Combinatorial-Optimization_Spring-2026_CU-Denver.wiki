This project: "Max flow in small electric power distribution", focuses on optimization of power flow in electric power system and its implementation based on graph theory.

## Team Members:
The project will be done by: 
## Khadija Amdored

This is a link of my
## personal page:
[[Khadija Amdored]]

## Abstract:
Efficient distribution of electrical power has become an increasingly important challenge as modern energy networks grow in scale and complexity. This project explores a simplified method for modeling and optimizing power flow within a small scale distribution system by applying principles from network flow theory. The system under study includes a single generation source, multiple substations, and several consumer endpoints, all connected through transmission lines that impose capacity limits.
To evaluate how power moves through the network, the electrical system is transformed into a directed flow graph. In this illustration, nodes correspond to physical components, while edges represent transmission lines with maximum allowable flow. A super sink node is added to enhance the demands of all consumer nodes, enabling the use of classical maximum flow algorithms. The Edmonds–Karp Algorithm—an implementation of the Ford–Fulkerson method that uses breadth first search BFS to locate augmenting paths—is employed to compute the maximum feasible power transfer.
Step by step manual calculations demonstrate how flow is gradually increased along available paths while respecting capacity constraints. This process highlights how bottlenecks emerge within the network and how they restrict the total achievable flow. By examining these limitations, the project provides insight into how network topology and line capacities influence overall system performance.
Although the model is intentionally simplified, the approach illustrates how optimization techniques can be applied to real electrical engineering problems. The methodology can be extended to larger and more complex systems, including smart grids, renewable energy integration, and vehicle to everything (V2X) infrastructures. This work highlights the practical value of flow based algorithms in designing power distribution networks that are both efficient and reliable.


## Bibliography
- [1] Davis P. Williamson, "Network Flow Algorithm", Cornell University,2019.
- [2] Ayman M. OTHMAN MOHAMED, "Graph-Based Power Flow Solution Methods for Electric Power Systems", Waterloo, Ontario, Canada, 2022.

## Repository Structure:

The files related to this project can be found in the following subfolder of the repository:

[Electric Flow Algorithm for Power Distribution - Khadija Amdored](https://github.com/Amdoredk/khadija-Amdored/tree/main/Electric_Flow_algorithm_Khadija)

## Final Project
[[Electric Flow algorithm]]

This folder contains:

- code for implementing the Edmonds–Karp algorithm
- Simulation files and results
- Documentation explaining the implementation and results

