# Minimum Spanning Trees

> Academic project · MATH 234 · DeVry University, B.S. Cybersecurity and Networking · October 2025

![Title slide](images/slide-01.webp)

## Overview

Prim's and Kruskal's algorithms, written in Python and checked against GraphOnline, finding the cheapest way to connect every point of a weighted network, then finding it again after the network changed.

## Key facts

| | | |
|---|---|---|
| Prim's | **20 → 16** | Total cost, before and after |
| Kruskal's | **14 → 10** | Total cost, before and after |
| Vertices | **6** | In the weighted graph |
| Slides | **12** | Full presentation |

## Same answer, different routes

**Prim's algorithm**  
Grows the tree from a single node, each time connecting the lowest-weight edge from the visited set to an unvisited node.

**Kruskal's algorithm**  
Sorts every edge by weight and adds the smallest one that does not form a cycle, using union-find.

## Build, verify, change, verify again

| | | |
|---|---|---|
| Prim's · original | **20** | Python and GraphOnline agree |
| Prim's · modified | **16** | Edge 0–1 removed, 2–3 → 2, 4–5 → 6 |
| Kruskal's · original | **14** | Python and GraphOnline agree |
| Kruskal's · modified | **10** | A cheaper tree after the change |

> Local weight changes directly affect global network cost.

## Real networks run on this

Greedy algorithms like these minimise cost, distance or energy while keeping every point connected.

**Computer networking**  
- The cheapest set of links that still reaches every node

**Telecommunications**  
- Connecting every site with the least cable

**Infrastructure planning**  
- Minimum cost, maximum connectivity

## Takeaway

Both algorithms produced identical minimum spanning trees, confirming their consistency and optimality.

## Evidence

- Full presentation (PDF): [MATH234-Minimum-Spanning-Trees-Presentation.pdf](MATH234-Minimum-Spanning-Trees-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-mst.html

![Slide 03](images/slide-03.webp)

![Slide 04](images/slide-04.webp)

![Slide 07](images/slide-07.webp)

![Slide 09](images/slide-09.webp)

![Slide 11](images/slide-11.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Back to the [index of academic projects](../README.md).
