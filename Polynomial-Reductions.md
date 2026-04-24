Author: [Raina Burton](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Raina-Burton)


Abstract:\\
A polynomial reduction is a way to relate the complexity of one problem to another and is useful for algorithm design and problem classification.\\




If $\Pi_1$ and $\Pi_2$ are two decision problems and there exists a polynomial-time function $R:\{0,1\}^*\to\{0,1\}^*$ such that, for every $x\in X,$ $\Pi_1(x)=\Pi_2(R(x)),$ we say that $\Pi_1$ polynomially reduces to $\Pi_2$ and denote this by $\Pi_1\propto\Pi_2.$ \\


\noindent\textbf{\underline{Designing Algorithms}}\\

If an algorithm $A$ exists for a problem $\Pi_2$ and we have that $\Pi_1\propto\Pi_2,$ then $\Pi_1$ can be solved by use of $A.$ Recalling that $\Pi_1(x)=\Pi_2(R(x)),$ a feasible algorithm for solving $\Pi_1$ consists of the subroutine: 


\begin{algorithm}
\begin{algorithmic}[1]
\Procedure{Reduction Subroutine}{}
\State Reduce $\Pi_1$ to $\Pi_2$
\State Use algorithm $A$ to solve $\Pi_2$
\State Return solution
\end{algorithmic}
\end{algorithm}





%reducing to $\Pi_2$ and using the associated algorithm to return the correct solution. \\

%For example the topological sorting algorithm is known to solve the shortest path problem on a directed acyclic graph in $O(V+E)$. To solve the longest path problem, we let our polynomial-time function flip the sign of each arc, ie, $R(c(e))=-|c(e)|$. $R(c(e)))$ runs in $O(|E|).$ Using this algorithm, we can find the longest path in $O(V+E).$ Of course this is a polynomial-time algorithm, so the longest path problem on a directed acyclic graph is in $P.$ \\

In general, if an algorithm only needs to call the reduction subroutine a polynomial number of times, this framework can be very useful and the presentation of this project will include an example of such a case.

%an example of polynomial reduction being used in algorithm design.




\noindent\textbf{\underline{Classifying Problems }}\\
\begin{itemize}
    \item \textbf{P:} A decision problem $\Pi$ is in $P$ if there exists a polynomial-time algorithm that solves it.
    \item \textbf{NP:} A decision problem is in $NP$ if there exists a polynomial time verification algorithm.
    \item \textbf{NP-Complete:} A problem $\Pi_2$ is NP-complete if $\Pi_2\in NP$ and for every problem $\Pi_1\in NP,$ $\Pi_1\propto\Pi_2.$
\end{itemize}




%Two problems $\Pi$ and $\Pi'$ are polynomially equivalent if $\Pi\propto\Pi'$ and $\Pi'\propto\Pi.$  but one need only show that $\Pi\propto\Pi'$ or $\Pi'\propto\Pi$ for the equivelence to hold.  \\

It's relatively straightforward to show a problem is in P or NP, but showing that for all $\Pi_1\in NP,$ $\Pi_1\propto\Pi_2$  was not done for any $\Pi_2$, until 1971 when Cook showed that the satisfyability problem is NP-Complete. Since then, and because of transitivity of polynomial reductions, to show a problem $\Pi_2$ is NP-complete, one must simply show that there exists an NP-complete problem $\Pi_1$ such that $\Pi_1\propto\Pi_2.$\\
%A problem $\Pi$ is NP-Complete if $\Pi\in NP$ and for all $\Pi'\in NP,$ $\Pi'\propto \Pi,$ which is a bit much to to prove. However, In 1971, since Cook showed that all problems in  NP reduce to the satisfiability problem and transitivity of PR, to show that some problem $\Pi$ is NP-Complete, one must simply define a polynomial reduction from any NP-Complete problem to $\Pi.$\\
