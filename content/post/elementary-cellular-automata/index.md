---
title: "How much can a cellular automaton compute?"
description: "Can a cell tell whether it belongs to a cluster of even or odd length if it can only interact with its two nearest neighbors?"
date: 2026-12-19T00:00:00-06:00
slug: elementary-cellular-automata
image: rule-150-diff.png
math: true
draft: false
categories:
  - Complex systems
tags:
  - Cellular automata
  - Computational modeling
  - Emergence
---

Consider a one-dimensional lattice of cells, each of which can be in one of two possible states, say, black or orange. At each time step, the state of a cell is determined by its current state and the states of its two nearest neighbors.

How many different systems can we construct with these restrictions? And how complex can their dynamics become?

These systems are known as *elementary cellular automata* (ECA).

I first explored these systems while taking a course on agent-based modeling and simulation at UNAM. In particular, I was interested in understanding how much of the behavior of a system could be inferred from the properties of its individual components.

## From local interactions to collective behavior

Let $s_i(t)\in\{0,1\}$ be the state of the $i$-th cell at time $t$. The dynamics of the system are given by

$$
s_i(t+1)=f(s_{i-1}(t),s_i(t),s_{i+1}(t)),
$$

where $f$ maps the states of three consecutive cells to one of the two possible states. All cells are updated simultaneously.

Since each cell can be in two different states, there are $2^3=8$ possible configurations of the neighborhood. For each of these configurations, we can assign either a zero or a one. Thus, the total number of possible rules is

$$
2^{2^3}=256.
$$

This is a relatively small number of rules, such that we can, in principle, explore the dynamics associated with each of them.

To visualize the evolution of the system, we can construct a space-time diagram, where each row corresponds to the state of the lattice at a given time and time increases downwards.

For the following simulations, I used NetLogo, periodic boundary conditions and a maximum of 200 iterations.

## How different can these rules be?

Starting from random initial conditions, one can qualitatively distinguish four types of behavior following Wolfram's classification.

- **Class I.** The system evolves towards a homogeneous state.
- **Class II.** The system evolves towards a configuration of stationary or periodic structures.
- **Class III.** The system exhibits irregular spatiotemporal patterns.
- **Class IV.** The system exhibits localized structures that can propagate and interact with each other.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px">
<img style="width:100%" src="rule-0.png" alt="Rule 0. After the initial row all cells are black.">
<img style="width:100%" src="rule-57.png" alt="Rule 57. Repeating structures persist through time.">
<img style="width:100%" src="rule-150.png" alt="Rule 150. Irregular orange and black patterns.">
<img style="width:100%" src="rule-110.png" alt="Rule 110. Localized structures move through a patterned background.">
</div>
<figcaption>Figure 1. Space-time diagrams for rules 0 and 57 (top) and 150 and 110 (bottom), from left to right. The initial conditions are random and the boundary conditions are periodic.</figcaption>
</figure>

All of these systems have the same number of states, the same dimensionality and the same range of interactions. The only difference between them is the function $f$.

Now, to what extent does the observed behavior depend on the initial conditions?

## Sensitivity to initial conditions

Consider rule 22. If we initialize the system with a single active cell, the resulting space-time diagram exhibits a fractal structure resembling the Sierpiński triangle.

However, if we evolve the same rule starting from random initial conditions, the resulting diagram appears considerably more disordered. One could think of the latter case as having multiple active cells generating structures that interact with each other.

Does this imply that the dynamics of the system are chaotic?

To explore this question, I considered two other elementary cellular automata, rules 105 and 150, both of which exhibit irregular patterns when initialized randomly.

For each rule, I generated a random initial configuration and evolved the system. I then changed the state of a single cell in the initial configuration and evolved the system again.

Let $s_i(t)$ and $\tilde{s}_i(t)$ be the states of the unperturbed and perturbed systems, respectively. We can define a local measure of the difference between both systems as

$$
d_i(t)=|s_i(t)-\tilde{s}_i(t)|.
$$

Thus, $d_i(t)=0$ if both cells are in the same state and $d_i(t)=1$ otherwise.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-105-original.png" alt="Rule 105 with the initial random configuration.">
<img style="width:100%" src="rule-105-changed.png" alt="Rule 105 after changing one initial cell.">
<img style="width:100%" src="rule-105-diff.png" alt="Differences between the two runs of rule 105.">
<img style="width:100%" src="rule-150-original.png" alt="Rule 150 with the initial random configuration.">
<img style="width:100%" src="rule-150-changed.png" alt="Rule 150 after changing one initial cell.">
<img style="width:100%" src="rule-150-diff.png" alt="Differences between the two runs of rule 150.">
</div>
<figcaption>Figure 2. Evolution of a single-cell perturbation for rules 105 (top) and 150 (bottom). From left to right, the unperturbed system, the perturbed system and their difference. In the last column, orange cells correspond to different states and black cells to identical states.</figcaption>
</figure>

The perturbation, initially localized at a single site, propagates through the lattice. Why do differences appear on the right side of the diagram so early if the cell I changed was on the left?

The boundary conditions are periodic. The first and last cells of the lattice are nearest neighbors. Thus, a perturbation propagating to the left eventually appears on the right. In either direction, information can propagate at most one lattice spacing per time step.

Observing that a perturbation propagates is insufficient to establish that the dynamics are chaotic.

In fact, for a finite lattice of $N$ cells, the total number of possible configurations is $2^N$. Since the dynamics are deterministic, the system must eventually revisit a previously visited configuration and enter a periodic orbit.

How does the characteristic time associated with this recurrence scale with system size? And what happens in the limit $N\rightarrow\infty$?

## Can a cellular automaton distinguish an even number from an odd number?

Consider now rule 132.

Starting from random initial conditions, I observed that some clusters of contiguous orange cells disappeared after a certain number of iterations, while others evolved towards a single stationary cell.

What determines whether a cluster disappears?

To explore this, I initialized the system with clusters of increasing size, each separated from the following cluster by a single black cell. The first cluster consisted of one orange cell, the second of two, and so on, up to a cluster of 18 cells.

<figure>
<img style="width:100%" src="rule-132.png" alt="Clusters shrink at both ends. Every other cluster leaves a vertical orange line.">
<figcaption>Figure 3. Evolution of rule 132 for clusters of increasing size. Each vertical orange line corresponds to a cell that remains active.</figcaption>
</figure>

Clusters consisting of an even number of cells disappear, while those consisting of an odd number of cells evolve towards a single stationary cell.

To understand why this happens, consider the transition table associated with rule 132. Here, 1 corresponds to an orange cell and 0 to a black cell.

| Neighborhood | 111 | 110 | 101 | 100 | 011 | 010 | 001 | 000 |
|---|---|---|---|---|---|---|---|---|
| Next state | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |

A cell in the interior of a cluster remains active, while the cells at its boundaries become inactive. An isolated active cell remains active indefinitely. Since a black cell always remains black, adjacent clusters cannot merge.

Therefore, for a cluster of length $n(t)\geq 2$ surrounded by black cells, its length decreases by two cells at each iteration,

$$
n(t+1)=n(t)-2.
$$

After $\lfloor n(0)/2\rfloor$ iterations, the remaining number of active cells is

$$
n_{\infty}=n(0)\bmod 2.
$$

Thus, by simply observing the final configuration of the system, we can determine whether the initial number of contiguous active cells was even or odd.

None of the individual cells has access to the total number of cells in the cluster. Each cell only has information about its immediate neighborhood. The parity of the initial cluster is a global property that can be computed through local interactions.

## What information is contained in the interactions?

When constructing a model of a complex system, we often start by identifying its individual components and proposing a set of interactions between them. We then study the collective behavior that arises from these interactions.

In the case of rule 132, we can follow this reasoning in the opposite direction.

Suppose we want to construct a system capable of determining the parity of a number. What local interactions between its components would allow us to perform this computation?

More generally, given a collective behavior, can we determine the microscopic rules necessary for its emergence? Are these rules unique? And how sensitive is the resulting behavior to modifications of the interactions?

These questions become particularly relevant when studying biological systems, where we often have access to observations of collective behavior but only partial information about the underlying microscopic interactions.

---

*Based on simulations I performed in 2023 for the course Modelación y simulación computacional basada en agentes at the Facultad de Ciencias, Universidad Nacional Autónoma de México.*
