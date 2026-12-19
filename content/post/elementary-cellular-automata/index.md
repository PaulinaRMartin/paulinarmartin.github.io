---
title: "Elementary cellular automata"
description: "Classification under random initial conditions, sensitivity to initial conditions and computational properties of elementary cellular automata."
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

## Agent-based modeling

### What is agent-based modeling?

In agent-based modeling, a complex system is described using a *bottom-up* approach. We propose individual, autonomous agents that interact locally with one another and with their environment according to relatively simple rules. The agents are the elements that give rise to the dynamics of the system or phenomenon we are interested in studying.

As the agents interact with their environment, they can adapt and modify their behavior. With the collection of agents we seek to reproduce some of the properties of complex systems, such as emergence and self-organization. Agent-based modeling thus allows us to describe and integrate different levels of organization (Railsback and Grimm, 2019).

### What is the bottom-up approach?

We start at the lower levels of organization to model a system at a higher level of organization. We first describe in detail the elements or subsystems that make up the system we want to study. We then bring these elements together and study the phenomenon or process that results from their interactions.

### When do we say that a system self-organizes?

When the elements of a system spontaneously tend to arrange themselves in an orderly manner, without an external agent imposing this order. This tendency of the elements to organize themselves is an emergent property of the system. We observe self-organization in the formation of patterns in biological, physical, chemical and even computational systems.

### What is an emergent property?

An individual cannot exhibit population growth, a single cell cannot form a tissue, a water molecule cannot form an ocean current, and we cannot assign a pressure or a temperature to a single atom of a pure substance. Likewise, a single cell of a cellular automaton cannot, on its own, determine the parity of a group of cells.

In each case, the property arises at a higher level of organization as a result of the interactions among the elements at a lower level of organization (Aziz-Alaoui and Bertelle, 2009).

## Elementary cellular automata

For this part of the exercise I used the NetLogo model `practica1_ejercicio1.nlogo`. I set the maximum number of iterations to 200 and the limits of both the \(x\) and \(y\) coordinates to \([-100,100]\). In the space-time diagrams, each row corresponds to the configuration of the automaton at a given time. Time increases from top to bottom.

### Classification under random initial conditions

I explored the rules using random initial conditions and periodic boundary conditions. Of the four classes in Wolfram’s classification, the one I encountered most frequently during the exploration was class 2.

#### Class 1. Rules 0, 40 and 224

Starting from a random initial configuration, the automata in Figure 1 reach a uniform state after a few iterations. In all three cases the cells turn black. In particular, for rule 0, all the cells are already black in the second row of the diagram.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-0.png" alt="Rule 0 turns black immediately.">
<img style="width:100%" src="rule-40.png" alt="Rule 40 approaches a uniform state.">
<img style="width:100%" src="rule-224.png" alt="Rule 224 approaches a uniform state.">
</div>
<figcaption>Figure 1. Class 1. Rules 0, 40 and 224, from left to right.</figcaption>
</figure>

#### Class 2. Rules 3, 57 and 131

In the space-time diagrams in Figure 2, the cells appear to be more or less “ordered.” They follow an alternating or periodic pattern. We can identify these states by following the structures that repeat themselves over time.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-3.png" alt="Alternating states under rule 3.">
<img style="width:100%" src="rule-57.png" alt="Repeating bands under rule 57.">
<img style="width:100%" src="rule-131.png" alt="Persistent patterns under rule 131.">
</div>
<figcaption>Figure 2. Class 2. Rules 3, 57 and 131, from left to right.</figcaption>
</figure>

#### Class 3. Rules 18, 22, 105 and 150

In Figure 3 we can distinguish recurring shapes, such as triangles and curved patterns. However, these shapes appear to be distributed at random throughout the diagram. During the time I let the systems evolve, I did not observe convergence to a uniform state, nor could I identify an oscillation or a repetition of the configuration as a whole. I could not distinguish a self-similar structure in these diagrams either.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-18.png" alt="Rule 18 under random initial conditions.">
<img style="width:100%" src="rule-22.png" alt="Irregular triangles under rule 22.">
<img style="width:100%" src="rule-105.png" alt="Rule 105 under random initial conditions.">
<img style="width:100%" src="rule-150.png" alt="Rule 150 under random initial conditions.">
</div>
<figcaption>Figure 3. Class 3. Rules 18 and 22 above, 105 and 150 below, from left to right.</figcaption>
</figure>

#### Class 4. Rules 110 and 169

At first sight, one could mistake the space-time diagrams in Figure 4 for those of class 3. If we look more closely at rules 110 and 169, we see that although the structures vary in size, they tend to follow the same orientations. We can trace vertical and diagonal lines throughout the diagrams. This last observation is reminiscent of the repetitive patterns we found in class 2. In this sense, we could say that class 4 is intermediate between classes 2 and 3.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-110.png" alt="Diagonal structures under rule 110.">
<img style="width:100%" src="rule-169.png" alt="Oriented structures under rule 169.">
</div>
<figcaption>Figure 4. Class 4. Rules 110 (left) and 169 (right).</figcaption>
</figure>

### Sensitivity to initial conditions

To analyze whether the behavior observed in the space-time diagrams of class 3 was chaotic, I studied the sensitivity of rules 105 and 150 to initial conditions.

For each rule, I generated a random initial configuration, held it fixed and let the system evolve. I then modified one bit of the same initial configuration and let the system evolve again. In particular, I changed the color of the patch at \((-77,100)\) from black to orange.

I calculated the difference between the two space-time diagrams patch by patch. If a patch had the same color in both diagrams, I assigned it a difference of 0. If the colors differed, I assigned it a difference of 1. I represented the former in black and the latter in orange.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-105-original.png" alt="Rule 105 with the initial random configuration.">
<img style="width:100%" src="rule-105-changed.png" alt="Rule 105 after changing one initial cell.">
<img style="width:100%" src="rule-105-diff.png" alt="Differences between the two runs of rule 105.">
<img style="width:100%" src="rule-150-original.png" alt="Rule 150 with the initial random configuration.">
<img style="width:100%" src="rule-150-changed.png" alt="Rule 150 after changing one initial cell.">
<img style="width:100%" src="rule-150-diff.png" alt="Differences between the two runs of rule 150.">
</div>
<figcaption>Figure 5. Evolution of a single-cell perturbation for rules 105 (top) and 150 (bottom). From left to right, the unperturbed system, the perturbed system and their difference. In the last column, orange cells correspond to different states and black cells to identical states.</figcaption>
</figure>

The first thing I noticed in the last column of Figure 5 was how much the difference diagrams resembled the space-time diagrams of class 3. Changing the state of a single cell in the initial configuration produced differences that extended to other cells as the system evolved. At first sight, the distribution of these differences seemed random.

Both rules were sensitive to the perturbation. However, sensitivity to initial conditions is only one of the properties used to characterize chaotic systems. In the context of iterated functions, Feldman (2012) considers four properties. The dynamical rule is deterministic, the orbits are bounded and aperiodic, and there is sensitive dependence on initial conditions.

**Determinism.** The functions we used to evolve the automata are deterministic. Given the states of a cell and its two nearest neighbors, the state of the cell at the following iteration is uniquely determined.

**Boundedness.** For an iterated function, the orbit is the sequence of values obtained as we iterate the function. For a cellular automaton, the orbit is the sequence of configurations through which the automaton passes. Each cell can take only two values, so on our finite lattice the orbit is bounded.

**Aperiodicity.** At first sight, the configurations in the diagrams do not seem to repeat themselves. However, for a lattice of \(N\) cells there are only \(2^N\) possible configurations. If we let the system evolve long enough, it will eventually return to a configuration it has visited before. Since the rule is deterministic, the sequence of configurations from then on will repeat itself. Thus, even if we do not observe a repetition in 200 iterations, the orbit of the finite automaton is eventually periodic.

### Computational properties

#### Rule 132

If we start with random initial conditions and let the system evolve, we see that some “clusters” of cells end up forming a vertical line, while others disappear after a certain number of iterations (Figure 6, left). By a cluster I mean one or more contiguous orange cells.

To study this rule in more detail, I fixed the initial configuration so that each cluster had one more cell than the preceding one. I started with one orange cell, followed by a black cell, two contiguous orange cells, a black cell, three contiguous orange cells, another black cell, and so on, until I reached a cluster of 18 orange cells (Figure 6, center).

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-132-random.png" alt="Some clusters leave vertical lines.">
<img style="width:100%" src="rule-132.png" alt="Every other cluster leaves a line.">
<img style="width:100%" src="rule-132-test.png" alt="One cluster leaves a single line.">
</div>
<figcaption>Figure 6. Rule 132. Random initial conditions (left), clusters of 1 to 18 cells (center) and a single cluster of unknown length (right).</figcaption>
</figure>

The clusters with an even number of cells disappeared, whereas those with an odd number were reduced to a single cell. At each iteration a cluster of two or more cells loses one cell at each end. Thus, a cluster of \(n\) cells, with \(n\) even, disappears after \(n/2\) iterations. A cluster of \(m\) cells, with \(m\) odd, is reduced to a single cell after \((m-1)/2\) iterations. This cell remains orange, giving rise to the vertical line in the diagram.

We can now take an arbitrary number of contiguous orange cells and use rule 132 to determine whether this number is even or odd. In the example on the right of Figure 6, the initial number of orange cells was odd.

#### Rule 30

Under random initial conditions, rule 30 is classified as a class 3 rule. The irregular behavior of this automaton has been used to generate pseudorandom numbers. In Figure 7 we can see that even when we fix a simple initial configuration, we recover much of the irregularity we observed with random initial conditions.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-30-random.png" alt="Rule 30 with a random initial configuration.">
<img style="width:100%" src="rule-30-fixed.png" alt="Rule 30 with a fixed initial configuration.">
</div>
<figcaption>Figure 7. Rule 30. Random (left) and fixed (right) initial conditions.</figcaption>
</figure>

On examining rule 30 more closely, we can describe the update as follows. First we look at the cell and its right neighbor. If both are in state 0 at time \(t\), the cell takes the state that its left neighbor had at time \(t\). Otherwise, it takes the opposite state.

If \(a\), \(b\) and \(c\) are the states of the left neighbor, the cell and the right neighbor, respectively, we can express rule 30 as a function that maps three bits to one bit (Gage, Laub and McGarry),

$$
f(a,b,c)=(a+b+c+bc)\bmod 2.
$$

### Evolution of rule 22

Starting with a single active cell at the center of the lattice, we obtain a fractal pattern similar to the Sierpiński triangle. When we evolve the same rule with random initial conditions (Figure 3, top right), it is difficult to distinguish any such order.

One way of thinking about the second initial condition is that we have several orange cells whose descendants begin to interact as the system evolves. The space-time diagram we observe is the result of these interactions.

### Cellular automata with a three-state alphabet

For an elementary cellular automaton with a neighborhood of radius one and two possible states, there are 256 possible rules. To determine the state of cell \(k\) at time \(t+1\), we consider the states of cells \(k-1\), \(k\) and \(k+1\) at time \(t\). Since each cell can take two values, there are \(2^3=8\) possible configurations of the neighborhood. To each of these eight configurations we can assign either of two states for the following iteration. We therefore have \(2^8=256\) rules.

We can apply the same reasoning to an automaton in which each cell can take three values, say white, gray and black, or 0, 1 and 2. We now have \(3^3=27\) configurations. Each of the 27 configurations can give rise to any of three states at the following iteration, so the number of possible rules is

$$
3^{27}=7\,625\,597\,484\,987.
$$

We can reduce this number considerably by considering *totalistic* rules, in which the next state of the cell depends only on the average of its state and those of its two nearest neighbors. The sum of the three states can take any integer value from 0 to 6. Thus, there are only seven possible averages. Assigning one of three states to each average gives us \(3^7=2,187\) rules.

## References

- Aziz-Alaoui, M. and Bertelle, C. (2009). *From System Complexity to Emergent Properties*. Springer.
- Feldman, D. (2012). *Chaos and Fractals: An Elementary Introduction*.
- Gage, D., Laub, E. and McGarry, B. [Cellular Automata: Is Rule 30 Random?](https://legacy.cs.indiana.edu/~dgerman/2005midwestNKSconference/dgelbm.pdf)
- Martínez, G. J., Adamatzky, A., Hoffmann, R., Désérable, D. and Zelinka, I. [On Patterns and Dynamics of Rule 22 Cellular Automaton](https://content.wolfram.com/uploads/sites/13/2019/06/28-2-1.pdf). *Complex Systems*, 28(2).
- Railsback, S. F. and Grimm, V. (2019). *Agent-Based and Individual-Based Modeling: A Practical Introduction*. 2nd ed. Princeton University Press.

---

*Translated from the first two parts of my 2023 report for Modelación y simulación computacional basada en agentes, Facultad de Ciencias, Universidad Nacional Autónoma de México.*
