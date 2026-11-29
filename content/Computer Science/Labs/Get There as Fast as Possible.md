---
title: Get There as Fast as Possible
date: 2025-04-24
tags: [c-plus-plus, java, csc-216, graphs, dijkstras-algorithm]
description: In this lab, you will implement Dijkstra's algorithm.
---

## 🔖 Background Information

Dijkstra's algorithm finds the shortest paths between nodes in a weighted graph. It was conceived by Edsger W. Dijkstra in 1956 and published three years later.

## 🎯 Problem Statement

Implement a version of Dijkstra's algorithm which takes a graph, a starting node, and an ending node as its arguments. It should return the length of the shortest path between the two nodes.

## ✅ Acceptance Criteria

Implement a function that takes the following arguments:

1. A graph of nodes, edges, and weights represented in any of the four canonical forms listed in the Dev Notes
2. A starting node
3. An ending node

It should then use Dijkstra's algorithm to calculate the shortest path between the two nodes. If no path exists between the two nodes, return -1.

Benchmark your code on a variety of different graphs and visualize your results.

## 📋 Dev Notes

It is your choice how you want to pass the graph data to the algorithm. You can represent the graph as:

* An edge list
* An adjacency list
* An adjacency map
* An adjacency matrix

Note: You are allowed to use built-in data structures from the standard library of the language that you are using except for graphs (i.e. hashmaps, queues, lists, etc.). You are NOT allowed to use any premade search algorithm on graphs that are part of the standard library.

## 🖥️ Example Output

```mermaid
graph TB
    A((1))-->B((2))
    A-->C((3))
    B-->D((4))
    C-->E((5))
    D-->C
    A-->E
```

Consider the directed graph shown above. Some sample outputs of your algorithm would be:

| Starting Node | Ending Node | Output |
| ---- | ---- | ---- |
| 1 | 2 | 1 |
| 1 | 5 | 1 |
| 2 | 5 | 3 |
| 5 | 1 | -1 |
| 2 | 1 | -1 |

## 📝 Thought Provoking Questions

1. Upload a visualization of the benchmarking data for your algorithm. Describe your general strategy for how you benchmarked the algorithm.
2. How did you represent the graph that was passed into the algorithm (i.e. edge list, adjacency list, adjacency map, or adjacency matrix)? Why did you choose this option?
3. Based on your graph, what is the time complexity of Dijkstra's algorithm? How confident are you in your answer?
4. Suppose you naively tried to solve this problem with a brute force algorithm. What is its time complexity? Support your answer with a short explanation.

## 💼 Optional Extra Credit

N/A

## 🔗 Useful Links

* [C++ Project Template](https://github.com/cmvandrevala/get-there-as-fast-as-possible-cpp-template)
* [Java Project Template](https://github.com/cmvandrevala/get-there-as-fast-as-possible-java-template)

## 📘 Works Cited

N/A
