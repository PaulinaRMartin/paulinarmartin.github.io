---
title: "Langton’s Loop: Self-Replication in Cellular Automata"
description: "Starting with a single loop in NetLogo, I counted how many loops continued to reproduce as the space around them filled up."
date: 2026-12-19T00:00:00-06:00
slug: langtons-loop
image: langton_loop_generacion6_t906.png
math: true
draft: false
categories:
  - Complex systems
tags:
  - Cellular automata
  - Computational modeling
  - Self-replication
---

Starting with a single loop, I counted two loops after 151 iterations, four after 302 and eight after 453. By the time the next generation had formed, there were fifteen. To account for the missing sixteenth loop, it helps to go back one generation. Of the eight loops I had counted, only seven were reproducing.

## Self-replication

In [Conway’s Game of Life](/p/game-of-life/), I used Gosper’s glider gun to produce a glider every 30 iterations. The distinction between the gun and the glider is important here. If we isolate one of the gliders on an empty lattice, it continues to move diagonally. In the case of Langton’s loop, the structure that separates from the parent can in turn construct another loop.

I implemented Langton’s loop in NetLogo using the transition rules and initial configuration provided in my course on agent-based modeling. I used nonperiodic boundaries. Each cell can take one of eight states. To update a cell, we consider its current state and those of its four nearest neighbors, above, below, to the left and to the right.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,260px),1fr));gap:12px">
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_0generacion.png" alt="A single square loop with a short arm."><small>t = 0</small></div>
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_151.png" alt="Two adjacent loops with arms pointing up and right."><small>t = 151</small></div>
</div>
<figcaption>Figure 1. The initial configuration and the first replication. One iteration corresponds to one simultaneous update of the lattice.</figcaption>
</figure>

The different colors along the interior of the loop correspond to a sequence of states that circulates around it. At the junction with the arm, a copy of this sequence travels along the arm. The signals determine when the arm extends and when it turns through 90 degrees. As the arm grows and closes on itself, it forms a second loop in which the sequence can circulate.

In Figure 1, compare the initial loop with the two loops at iteration 151. The newly formed loop on the right has the same configuration as the one I placed on the lattice initially. The parent, on the left, has changed. Its arm now points upwards.

## Population growth

I counted the initial loop as generation 1 and recorded the state of the system at intervals of 151 iterations. At each observation I distinguished between loops that were reproducing, those that were dying and those that were already dead. A dead loop still occupies space on the lattice, so I included it in the total.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,260px),1fr));gap:12px">
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion2_t302.png" alt="Four loops after two rounds of replication."><small>t = 302</small></div>
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion3_t453.png" alt="Eight loops at the first appearance of a dying loop."><small>t = 453</small></div>
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion4_t604.png" alt="Fifteen loops surrounding the first inactive loop."><small>t = 604</small></div>
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion5_t755.png" alt="A growing group of 25 loops."><small>t = 755</small></div>
</div>
<figcaption>Figure 2. Generations 3 through 6, in chronological order. Each panel shows the same region of the lattice.</figcaption>
</figure>

| Iteration | Generation | Reproducing | Dying | Dead | Total |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 1 | 1 | 0 | 0 | 1 |
| 151 | 2 | 2 | 0 | 0 | 2 |
| 302 | 3 | 4 | 0 | 0 | 4 |
| 453 | 4 | 7 | 1 | 0 | 8 |
| 604 | 5 | 10 | 4 | 1 | 15 |
| 755 | 6 | 14 | 6 | 5 | 25 |
| 906 | 7 | 18 | 10 | 11 | 39 |
| 1057 | 8 | 22 | 14 | 21 | 57 |

The counts in the last two columns can be checked by following the same group of loops over two consecutive generations. At iteration 453, one loop was dying. At iteration 604, one was dead and four were dying. At iteration 755, there were five dead loops. The same relation holds for each pair of consecutive observations in the table.

Let \(N_g\) be the total number of loops present at generation \(g\), and \(R_g\) the number reproducing. In the eight generations I recorded, the increase in the total population between successive observations was precisely the number of reproducing loops at the earlier observation,

$$
N_{g+1}-N_g=R_g.
$$

For example, of the 39 loops present at iteration 906, 18 were reproducing. At iteration 1,057 I counted 57 loops, of which 22 were reproducing. By then, fewer than half of the structures visible on the lattice were producing new loops.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,260px),1fr));gap:12px">
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion6_t906.png" alt="A crowded center surrounded by loops with outward-pointing arms."><small>t = 906</small></div>
<div style="text-align:center"><img style="width:100%;height:auto" src="langton_loop_generacion7.png" alt="A second view of the colony with colored signals around its perimeter."><small>Additional snapshot</small></div>
</div>
<figcaption>Figure 3. Generation 7 at iteration 906 and a second snapshot for which the iteration was not recorded.</figcaption>
</figure>

The difference between the center and the periphery is particularly evident in Figure 3. In the center, the colored signals have disappeared from many of the loops, but their square outlines remain. Along the periphery we can still identify arms extending into unoccupied regions. As the colony grows, the space available to a particular loop depends on where it is located within the colony.

## How many loops continue to reproduce?

In my original analysis I wrote down the number of reproducing loops in each generation,

$$
1,\;2,\;4,\;7,\;10,\;14,\;18,\;22,
$$

and took the differences between consecutive terms,

$$
1,\;2,\;3,\;3,\;4,\;4,\;4.
$$

The increment of three occurred twice and the increment of four occurred three times. I conjectured that an increment of five would occur four times, giving 27, 32, 37 and 42 reproducing loops in the next four generations. These values were an extrapolation. I stopped counting at generation 8.

There is a spatial limit to any such extrapolation. Allowing for the space between adjacent loops, I assigned an area of \(11\times11=121\) lattice sites to each inactive loop. Dividing the area \(A\) of the lattice by this area gives a rough estimate of the number of loops that could fit,

$$
N_{\mathrm{area}}=\left\lfloor\frac{A}{121}\right\rfloor.
$$

My original notes specify a 100 × 100 lattice in the methods and use 22,500 sites in the calculation. The first area gives 82 loops and the second gives 185. Neither number is an observed final population. The estimate also ignores the shape of the space left along the boundaries.

Even if we knew exactly how many loops could fit on the lattice, this would tell us little about when a particular loop would stop reproducing. At iteration 604, most of the lattice was still empty, yet one loop was already dead. What mattered for that loop was the space immediately around it.

## References

- Langton, C. G. (1984). [Self-reproduction in cellular automata](https://www.sciencedirect.com/science/article/pii/0167278984902562). *Physica D: Nonlinear Phenomena* **10**, 135–144.
- [Description of Langton’s loop and its construction sequence](https://fab.cba.mit.edu/classes/865.24/topics/self_replication/Tempesti.pdf#page=3).

---

*Based on my NetLogo simulations for the 2023 course Modelación y simulación computacional basada en agentes at the Facultad de Ciencias, Universidad Nacional Autónoma de México.*
