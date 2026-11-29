---
title: Problem Set 15
tags: [csc-216]
description: This problem set is from week fifteen of the course.
---

Consider the graph shown below.

```mermaid
graph TB
    A((1))-->B((2))
    A-->C((3))
    B-->D((4))
    C-->E((5))
    C-->F((6))
    C-->G((7))
    D-->B
    E-->C
    D-->A
    G-->E
    C-->A
```

1. Is this a directed or undirected graph?
2. Is this a strongly connected graph?
3. Is (5) reachable from (2)? If so, what path can you follow?
4. Write out an edge list for this graph.
5. Write out an adjacency list for this graph.
6. Write out an adjacency map for this graph.
7. Write out an adjacency matrix for this graph.
8. Write out the transitive closure for this graph.
9. What are the incoming neighbors of node (3)?
10. What are the outgoing neighbors of node (1)?
11. Write out the nodes that you encounter (in order) as you perform a depth-first search, starting at (2).
12. Write out the nodes that you encounter (in order) as you perform a breadth-first search, starting at (3).
