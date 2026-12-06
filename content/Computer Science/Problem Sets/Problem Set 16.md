---
title: Problem Set 16
tags: [csc-216]
description: This problem set is from week sixteen of the course.
---

Consider the graph shown below.

```mermaid
graph TB
    A((1))-->B((2))
    A-->D((4))
    C((3))-->E((5))
    C-->F((6))
    D((4))-->C
    D-->G((7))
    B-->H((8))
    G-->F
    B-->E
    B-->C
```

1. Write out the nodes that you encounter (in order) as you perform a depth-first search, starting at (1).
2. Write out the nodes that you encounter (in order) as you perform a breadth-first search, starting at (1).
3. Write out the transitive closure for the graph.
4. Write out the topological ordering of the graph.
5. Assume for this problem that the graph above is redrawn as an undirected, unweighted graph with the same edges and vertices. Draw a minimum spanning tree for this new graph.
