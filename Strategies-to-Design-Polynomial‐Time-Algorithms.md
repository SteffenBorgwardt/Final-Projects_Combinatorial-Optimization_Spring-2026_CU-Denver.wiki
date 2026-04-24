#### **Author** [Lanqing Zhao](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Lanqing-Zhao)

## Abstract
In the areas of algorithm and time-complexity, many of the problems are NP-hard or NP-complete, and thus they do not have exact and efficient polynomial-time solutions. This project studies some fundamental paradigms to transform algorithms into pseudo-polynomial time or polynomial-time solutions from NP-hard or NP-complete. In this project, we will primarily focus on geometric improvement approach, dynamic programming, and bit-scaling and explore certain algorithms that follow such paradigms.

For geometric improvement approach, the core idea is in each step to make improvement that is proportional to the gap between current value of objective and the optimal in the iterative algorithm so that the algorithm can terminate in polynomial time. Mathematically speaking, it is to say: for objective value $z^i$ in step $i$ and $z^{i+1}$ in step $i+1$ that satisfies 

 $$z^i - z^{i+1} \geq \alpha(z^i - z^*)$$ 

with $$0 < \alpha \leq 1$$

$z^*$ is the optimal.

the algorithm terminates at $\log (\frac{z^1-z^*}{\alpha})$ iterations. This framework serves as the key idea for maximum augmenting path.

The second paradigm is dynamic programming, and its core idea is to recursively solve overlapping subproblems in a complex optimization problem rather than to evaluate all outcomes. In practice, we typically use two-dimensional table to update our outcome and obtain solutions. We will focus on a case-study of knapsack problem and show that the time complexity is of $O(nW)$, a pseudo-polynomial-time solution. Then we will also explore possible approximation algorithm like Fully Polynomial-Time Approximation Scheme (FPTAS) that can achieve polynomial-time approximated solution.

The last one will be the application of bit-scaling method primarily in network flow problems. The scaling method is applied when the algorithm depends on the large magnitude of of input, and such large number will often be in pseudo-polynomial time. The bit-scaling method will decompose the input U into binary bits of U, and in each step we will solve and refine the approximation of the original problem. We will start with the roughest approximation (the highest bit) and move forward toward the lowest, thereby reducing the error during each step. In the end, instead of solving a $O(U)$, we eventually solve $O(\log_2 U)$.

### Project Folder
[The link](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/tree/main/Strategies%20to%20Design%20Polynomial-Time%20Algorithms)

This folder will contain the deliverables including final poster.
### Bibliography
R.K. Ahuja, T.L. Magnanti, J. B. Orlin, **Network Flows**, Prentice-Hall, 1993