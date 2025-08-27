### Overview
A k-d tree is a binary space-partitioning data structure used for organizing points in a k-dimensional space. We use a 3D k-d tree to store and efficiently query the millions of photons generated for the caustic photon map.

The primary advantage of a k-d tree is its ability to perform spatial queries, most notably the k-Nearest Neighbors (k-NN) search, much faster than a linear search. Instead of comparing a query point against every single photon, the tree's hierarchical structure allows us to discard large regions of space, drastically reducing the number of comparisons needed.

### Tree Construction
The k-d tree is built once, after all photons have been traced and stored. The process recursively partitions the set of photons.

1. Axis Cycling:
The partitioning is performed by splitting the set of photons along a plane perpendicular to one of the coordinate axes. The axis of division cycles with each level of depth in the tree: first the X-axis, then the Y-axis, then the Z-axis, and so on.

2. Median Splitting:
For a given set of photons and a given axis, the algorithm finds the median photon along that axis. This median photon acts as the pivot for the partition.
      * All photons with a smaller coordinate value on that axis are placed in the "left" child node.
      * All photons with a larger coordinate value are placed in the "right" child node.

3. Nodes: This process generates two types of nodes:
      * ***Internal Nodes***: These nodes store the splitting axis (X, Y, or Z), the position of the splitting plane (the median's coordinate), and pointers to their left and right children.
      * ***Leaf Nodes***: When a node contains fewer photons than a predefined threshold, the partitioning stops, and that node becomes a leaf. It directly stores a small list of the photons within its spatial region.

Our implementation builds the tree iteratively using a stack, which is more efficient and avoids the stack depth limitations of a purely recursive approach.

### k-Nearest Neighbors (k-NN) Search
Once built, the tree is ready to perform fast nearest-neighbor searches.

1. ***Descent:***
The search starts at the root of the tree. At each internal node, the algorithm compares the query point's coordinate with the node's splitting position. This determines whether to traverse to the left or right child first—the one containing the query point. This process continues until a leaf node is reached.

2. ***Candidate Gathering:***
At the leaf node, the distances from the query point to all photons within that leaf are calculated. A sorted list of the k best candidates found so far is maintained. This list also defines a current search radius, determined by the distance to the farthest of the k candidates.

3. ***Backtracking and Pruning:***
This is the key to the k-d tree's efficiency. As the algorithm traverses back up the tree from the leaf, it performs a crucial check at each parent node:
      * It determines if the current search sphere (centered at the query point with the current search radius) intersects the splitting plane of the node.
      * If it does not intersect, it means that the entire other branch of the tree cannot possibly contain any photons closer than the ones already found. That entire branch is pruned (ignored), saving a massive amount of computation.
      * If it does intersect, the algorithm must then also traverse down the other branch to check for potentially closer candidates.

This intelligent pruning strategy ensures that only the relevant regions of space are ever explored, making the search extremely fast on average.