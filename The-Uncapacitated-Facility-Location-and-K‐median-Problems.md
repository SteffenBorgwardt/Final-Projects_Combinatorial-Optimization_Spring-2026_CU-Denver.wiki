The contributors to this project were:
[John Pflugh](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/John-Pflugh)

## Abstract

We consider the Uncapacitated Facility Location Problem (UFLP) -- how to determine, given a set of clients and a set of possible facilities, which facilities should be built to minimize the sums of service costs (the costs of assigning clients to facilities) and facility costs (the costs of opening facilities) subject to certain constraints (especially, that each client must be assigned to an open facility). Our discussion is focused on the most typical form of the problem, the metric UFLP, where the service costs are metric; we explain the difference between the metric and non-metric cases (we emphasize the importance of the triangle inequality for obtaining approximation guarantees) and how polynomial-time constant factor approximations cannot be guaranteed for the non-metric UFLP. The polynomial-reduction of metric UFLP to the Minimum Weight Set Cover, and the NP-Hardness of UFLP, are described. We present the standard formulation of the UFLP as an Integer Program, and propose a formulation for UFLP as an independence system for combinatorial optimization. We briefly discuss the classic non-polynomial-time greedy algorithm for UFLP.

Another, closely related problem, the k-median problem, is noted. We mention -- but do not elaborate in depth on -- local-search methods for k-median.

The bulk of our project concerns efficient approximation algorithms for UFLP. In some detail, we explain LP-rounding algorithms, which form the basis for most approaches to UFLP. Special attention is given to the application of LP-rounding in Jain and Vazirani's primal-dual algorithm, and to the significance of this result to the k-median problem. The Dual-Fitting algorithm, and greedy augmentation improvements, are also considered, as is the specific algorithm of this class that gives the current best performance guarantee. For each of these primal-dual methods, we give a statement of the algorithm, complexity, performance guarantee, and proofs of these properties where viable.

Examples are provided of applications of the UFLP -- metric and nonmetric -- to practical problems, with special emphasis on the best ways the formulate such problems. We discuss, broadly, practical considerations for IP and primal-dual approaches to UFLP, including examples of practical runtime. Some example plots of facility location problems are given. Within this context, we mention capacitated facility location problems and the generalized, universal facility location problems.

## Project Files

Files for this project can be found at [The Uncapacited Facility Location and K-Median Problems Files](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/tree/main/The%20Uncapacitated%20Facility%20Location%20and%20K-Median%20Problems)

## Bibliography
