---
title: "Conway’s Game of Life: Initial Conditions, Self-Organization and Computation"
description: "In my NetLogo simulations, a lattice that was initially half full took more than 700 iterations to settle. At 85% occupancy, most of the cells died in a single iteration."
date: 2026-12-19T00:00:00-06:00
slug: game-of-life
image: torus.png
draft: false
categories:
  - Complex systems
tags:
  - Cellular automata
  - Computational modeling
  - Emergence
---

In one of my simulations of Conway’s Game of Life, only five of the 10,000 cells were alive. The graph of the number of live cells was a horizontal line. On the lattice, however, the five cells appeared to move diagonally across the screen.

I came across this example while comparing the time it took the system to stabilize for two different initial conditions. In most of the simulations I could identify this time by looking at the number of live cells and then at the structures that remained on the lattice. In the case of the five cells, it was less clear to me what I meant by *stabilize*.

## The Game of Life

In the [elementary cellular automata](/p/elementary-cellular-automata/) I studied previously, the state of a cell depended on its own state and those of its two nearest neighbors. In John Conway’s Game of Life, the cells occupy a two-dimensional square lattice. Each cell has eight neighbors, the four cells with which it shares an edge and the four with which it shares a vertex. Together these constitute its *Moore neighborhood*.

I implemented the Game of Life in NetLogo. At each iteration the model counted the number of live neighbors of each cell and updated all the cells simultaneously according to the following rules.

| Live neighbors | Initially alive | Initially empty |
| --- | --- | --- |
| 0 or 1 | Dies from isolation | Remains empty |
| 2 | Survives | Remains empty |
| 3 | Survives | Becomes occupied |
| 4 to 8 | Dies from overcrowding | Remains empty |

I used a 100 × 100 lattice and distributed the live cells at random, initially occupying either 50% or 85% of the lattice. I also varied the boundary conditions. I used fixed boundaries, periodic boundaries in one direction (a cylinder) and periodic boundaries in both directions (a torus).

## Random initial conditions

### 50% of the cells occupied

I ran ten simulations starting with half of the cells occupied. During the first few iterations the number of live cells decreased rapidly. Subsequently, I could distinguish groups of cells separated by increasingly large empty regions. Some of these groups disappeared, while others grew and came into contact with neighboring groups.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:8px;align-items:center">
<img style="width:100%;height:auto" src="50-start.png" alt="Random initial configuration with half the cells alive.">
<img style="width:100%;height:auto" src="50-middle.png" alt="Clusters of live cells during the simulation.">
<img style="width:100%;height:auto" src="50-late.png" alt="Small groups of cells separated by empty regions.">
</div>
<figcaption>Figure 1. Three stages of a simulation starting with 50% of the cells occupied, in chronological order.</figcaption>
</figure>

The time it took the system to settle varied from 710 to 1,540 iterations, with an average of 1,188. In most runs, the number of live cells eventually remained constant. The mean population I recorded was 286 cells, corresponding to 2.86% of the lattice.

In one run, however, the population continued to oscillate between approximately 350 and 370 cells. On examining the lattice, I found two *pulsars*. A pulsar returns to its original configuration every three iterations. The number of cells that make up the pulsar varies during the cycle, hence the oscillations in the population.

### 85% of the cells occupied

Starting with 85% of the cells occupied, almost the entire lattice turned black after the first iteration. By the third iteration, at most 20 of the 10,000 cells remained alive. In approximately half of the runs the lattice was empty.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:8px;align-items:center">
<img style="width:100%;height:auto" src="85-start.png" alt="Initial configuration with 85% of the cells alive.">
<img style="width:100%;height:auto" src="85-1.png" alt="Only scattered live cells remain after one iteration.">
<img style="width:100%;height:auto" src="85-2.png" alt="The lattice after two iterations.">
<img style="width:100%;height:auto" src="85-3.png" alt="The lattice after three iterations.">
</div>
<figcaption>Figure 2. Initial configuration and the first three iterations for an initial occupancy of 85%, in reading order.</figcaption>
</figure>

At this initial density, most live cells had at least four live neighbors and died from overcrowding. Many of the few cells that survived the first iteration were then left with fewer than two neighbors and died from isolation.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:8px;align-items:center">
<img style="width:100%;height:auto" src="50-count.png" alt="The population falls, fluctuates for over a thousand iterations and settles into small oscillations.">
<img style="width:100%;height:auto" src="85-count.png" alt="The population drops almost to zero in the first iteration.">
</div>
<figcaption>Figure 3. Number of live cells as a function of time for initial occupancies of 50% and 85%, respectively. The horizontal axes span 1,750 and 10 iterations. The vertical scales also differ.</figcaption>
</figure>

The difference between the two initial conditions is particularly apparent if we compare the time scales in Figure 3. In the time it took the second population to reach an almost empty lattice, the first population had barely begun its decline. Although we initially placed 3,500 more live cells on the second lattice, within a few iterations there were very few cells left that could interact with one another.

I observed this difference for all three choices of boundary conditions.

## Still lifes, oscillators and gliders

Among the structures that remained on the lattice I identified blocks, beehives, loaves, boats, tubs and ponds. These are known as *still lifes*. In a block, for example, the four live cells occupy a 2 × 2 square. Each has three live neighbors and survives. No empty cell surrounding an isolated block has three live neighbors, so the block remains unchanged.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:8px;align-items:center">
<img style="width:100%;height:auto" src="patterns.png" alt="A block and a blinker.">
<img style="width:100%;height:auto" src="still.png" alt="Beehives and a pond.">
<img style="width:100%;height:auto" src="glider.png" alt="A solitary five-cell glider on an otherwise empty lattice.">
</div>
<figcaption>Figure 4. Configurations observed in different runs starting at 85% occupancy. A block and a blinker, beehives and a pond, and a glider, respectively.</figcaption>
</figure>

I also observed oscillators of period two, such as the blinker and the beacon. A blinker consists of three contiguous cells arranged along a row or a column. If we start with a horizontal blinker, the two cells at the ends die and the cells immediately above and below the central cell become occupied. One iteration later we recover the horizontal blinker. Unlike the pulsar, the blinker has the same number of live cells throughout its cycle.

The five cells I mentioned at the beginning formed a *glider*. Like the blinker, the glider changes shape. After four iterations it recovers its original shape, displaced by one lattice spacing in each direction. What moves across the lattice is the configuration. The individual cells occupy fixed positions.

In this particular run the boundaries were periodic in both directions. There were no other live cells with which the glider could interact, and each time it crossed a boundary it reappeared on the opposite side. After some time it seemed to me that the glider was following the same path.

I did not measure the recurrence time in the simulation. We can, however, calculate it for an isolated glider on this lattice. After 100 diagonal displacements, both coordinates return to their initial values modulo 100. Each displacement takes four iterations, so we recover the original configuration after 400 iterations. Throughout this time the population graph is a horizontal line.

## Gosper’s glider gun

In the previous simulations I had little control over which structures would form. To study the effect of the boundaries on a moving pattern, I used the same initial configuration in all three cases. I started with Gosper’s glider gun.

The gun consists of two oscillating structures, known as queen bee shuttles, stabilized by two blocks. In the initial configuration I used, I observed the first glider at iteration 15. From then on, the gun emitted a glider every 30 iterations. The gliders moved along the same diagonal, forming a stream.

<figure>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,225px),1fr));gap:8px;align-items:center">
<img style="width:100%;height:auto" src="fixed.png" alt="A stream of gliders approaching a fixed boundary.">
<img style="width:100%;height:auto" src="cylinder.png" alt="Gliders reappear across the periodic boundary of a cylinder.">
<img style="width:100%;height:auto" src="torus.png" alt="A diagonal stream of gliders returns to the gun on a torus.">
</div>
<figcaption>Figure 5. Gosper’s glider gun under three boundary conditions. In order, a lattice with fixed boundaries, a cylinder and a torus.</figcaption>
</figure>

With **fixed boundaries**, the stream ended at the edge of the lattice. On the **cylinder**, the gliders crossed one periodic boundary and reappeared on the opposite side.

On the **torus**, the stream crossed the right boundary near the lower right corner and reappeared near the upper left corner. The gliders continued along the diagonal until they reached the gun that had produced them. The interaction destroyed the gun.

There are two different senses in which we can speak of periodicity here. The gun returns to its original configuration every 30 iterations as long as nothing interferes with it. On an unbounded, otherwise empty lattice, each time the gun completes a cycle there is one more glider. The configuration of the entire lattice therefore never repeats. On the torus I used, the gliders eventually interfered with the periodic motion of their own source.

## Controlling the initial configuration

In the runs with random initial conditions, I identified a glider in only one of the simulations starting at 85% occupancy. With the gun I could specify where a glider would appear, the direction in which it would travel and the time interval between successive gliders. I used exactly the same update rules in both experiments.

By choosing the relative positions of two guns, for example, we can arrange for their streams to intersect. Whether two gliders actually collide will also depend on when each is emitted. In this way, the spatial arrangement and the phase of the oscillators become part of the initial conditions we need to specify.

### A Turing machine in the Game of Life

In the simulation on the torus, the gliders eventually destroyed the structure that produced them. In Paul Rendell’s implementation of a Turing machine, the trajectories of gliders are arranged so that their interactions with other structures allow us to store and modify information.

A Turing machine reads one symbol at a time from a tape. The symbol it reads and the current state of the machine determine which symbol it writes, the direction in which it moves along the tape and its next state. In [the machine Rendell constructed in 2000](https://rendell-attic.org/gol/tm.htm), there are three states and three symbols. To carry out a single such operation, the cellular automaton evolves for 11,040 generations.

<figure>
<img style="width:100%;height:auto" src="rendell-universal.jpg" alt="A programmable machine connected to two diagonal stacks of memory cells. One holds the input and the other the program.">
<figcaption>Figure 6. A later, universal Turing machine implemented in the Game of Life. Drawing by Alan McKenzie (2019, Fig. 3), adapted from Rendell (2009).</figcaption>
</figure>

Consider the two diagonal rows of structures in Figure 6. Each of the repeated structures is a *memory cell*. Here the word “cell” has a different meaning from the one we have been using so far. A single memory cell occupies many sites on the lattice and can confine up to three gliders. The presence or absence of a glider in each of three positions gives us eight possible combinations, so we can represent eight different symbols.

In the simulation with random initial conditions, I followed a glider as it moved indefinitely across an otherwise empty lattice. In the machine, a glider can remain in motion within a memory cell while the symbol stored in that cell remains unchanged. In both cases, each site on the lattice is updated by counting its eight neighbors.

## Reversibility

One last observation follows from the simulations in which all the cells died. Given the configuration of the lattice at a particular iteration, we can determine the configuration at the following iteration. Can we also determine the configuration at the preceding one?

Consider the first iteration at which the lattice was empty. At the preceding iteration at least one cell was alive. If we let the simulation run for one more iteration, we obtain the same empty lattice, this time preceded by an empty lattice.

Thus, even in a single run, we have two different predecessors for the same configuration. The Game of Life is deterministic, but it is irreversible.

### Gardens of Eden

In the previous example we found two predecessors for the empty lattice. There is a second way in which we can fail to reconstruct the past. We can specify a configuration for which there is no possible preceding configuration. Such a configuration is called a *Garden of Eden*. We can draw it on the lattice at time zero, but we will never obtain it after even one iteration, regardless of our choice of initial conditions.

On the finite lattice I used in NetLogo, the two observations are related by a counting argument. There are 2<sup>10,000</sup> possible configurations. If we list each configuration alongside its successor, the two columns have the same length. Since the empty lattice appears more than once in the second column, at least one configuration must be missing from it.

On an infinite square lattice this counting argument no longer works. The **Garden of Eden theorem**, proved in two directions by Edward Moore and John Myhill, gives us a related result. A cellular automaton on this lattice has a Garden of Eden if and only if two distinct configurations that differ at only finitely many sites have the same successor.

For the Game of Life it suffices to consider an empty lattice and a lattice with a single live cell. The two configurations differ at exactly one site. The isolated cell dies and no new cells are born, so both lattices are empty after one iteration. The theorem tells us that Gardens of Eden exist, although this argument gives us no indication of what they look like.

<figure>
<div style="display:flex;flex-wrap:wrap;align-items:center;justify-content:space-evenly;gap:12px">
<img src="Orphan3b.png" alt="Garden of Eden 3b by Nicolay Beluchenko.">
<img src="Orphan4.png" alt="Garden of Eden 4 by Achim Flammenkamp.">
<img src="Orphan13x13.png" alt="A 13 by 13 orphan by Marijn Heule and collaborators.">
</div>
<figcaption>Figure 7. Three examples from LifeWiki, in order of appearance. Garden of Eden 3b (Nicolay Beluchenko, 2006), Garden of Eden 4 (Achim Flammenkamp, 2004) and a 13 × 13 pattern (Marijn Heule and collaborators, 2012).</figcaption>
</figure>

The finite patterns in Figure 7 are called *orphans*. Both the live and the dead cells specified in each pattern matter. No choice of cells outside the specified region can make the pattern appear after an iteration. Thus any configuration containing one of these patterns is a Garden of Eden.

## References

- [Life Lexicon. Gosper glider gun](https://conwaylife.com/ref/lexicon/lex_p.htm#p30gun).
- Rendell, P. (2000). [A Turing Machine in Conway’s Game of Life](https://rendell-attic.org/gol/tm.htm).
- McKenzie, A. (2019). [Reality and Super-Reality: Properties of a Mathematical Multiverse, Figure 3](https://research-repository.st-andrews.ac.uk/bitstream/handle/10023/19103/McKenzie_2019_Axiomathes_Reality_CC.pdf?isAllowed=y&sequence=1#page=6).
- Kari, J. [Cellular automata lecture notes, Section 2.4. Garden of Eden theorem](https://cs.ioc.ee/~silvio/2013/ca/kari-ca-notes-2011.pdf#page=26).
- [LifeWiki. Garden of Eden](https://conwaylife.com/wiki/Garden_of_Eden).

---

*Based on my NetLogo simulations for the 2023 course Modelación y simulación computacional basada en agentes at the Facultad de Ciencias, Universidad Nacional Autónoma de México.*
