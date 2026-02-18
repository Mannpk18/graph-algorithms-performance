# Graph Algorithms Performance Analysis

## Overview
Implementation and comparison of shortest path algorithms on a real transit dataset.

The goal was not just to implement algorithms, but to understand when each algorithm should be used.

---

## Algorithms Implemented
- Dijkstra
- Bellman-Ford
- A*
- Floyd-Warshall

---

## Dataset
London Underground transit network.

Nodes represent stations.  
Edges represent connections between stations.

---

## Objective
Compare algorithm behavior under real-world conditions:
- runtime performance
- memory usage
- scalability
- correctness under different constraints

---

## Key Observations

Dijkstra:
Fast for graphs with non-negative weights.

Bellman-Ford:
Handles negative weights but slower.

A*:
Most efficient when a good heuristic is available.

Floyd-Warshall:
Useful for all-pairs shortest paths but memory heavy.

---

## What This Project Demonstrates
- algorithmic reasoning
- performance measurement
- understanding tradeoffs
- debugging complex logic

---

## What I Learned
The “best” algorithm depends on constraints, not theoretical complexity.
