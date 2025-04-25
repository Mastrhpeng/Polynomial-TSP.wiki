Welcome to the Polynomial-TSP wiki!

This page summarizes the idea behind the polynomial "heuristic" (well, I haven't found a counter-example yet) in simple terms. 

The algorithm uses a shortest-path-faster-algorithm (SPFA) architecture as main algorithm. With G = (V,E), where V = set of nodes encoding 2-SWAP operations, and the edges represent the connection from one 2-SWAP to another 2-SWAP.

A 2-SWAP is essentially a 2-OPT without any crossing that necessitate a swap, i.e. as long as the relaxation step allows, then a 2-SWAP will be performed on the tour and updates the distance array/dictionary.

Empirically, I haven't found a counter-example (i.e. a 2D symmetric matrix with positive weights), that produces a sub-optimal result for this algorithm.

The graph below also shows that the algorithm runs in polynomial time, empirically. From the picture, below it shows on average the algorithm runs in O(n^4). 

![image](https://github.com/user-attachments/assets/cd57b0a8-ced5-431d-90c4-be7d6830c3eb)


It has been a mission personally for me to find a polynomial algorithm that produces optimal tour for the travelling salesman problem, just imagine what possibilities can there be if P = NP!

The attempted proof I attached in my repo is only provisional, i.e. I am improving the algorithm and the proof for this algorithm.

