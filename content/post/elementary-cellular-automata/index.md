---
title: "How much can a cellular automaton compute?"
description: "Under rule 132, a cluster of 17 orange cells leaves a vertical line. A cluster of 18 disappears. Each cell sees only its two nearest neighbors."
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

I placed one orange cell on a black background, left a space, placed two orange cells, left another space, then three, and so on up to eighteen. After nine iterations, nine isolated orange cells remained. The distance between successive cells increased from left to right.

It is easier to see what happened if we keep a record of the intermediate steps. In the middle panel of Figure 1, the first row is the initial configuration I just described. Each subsequent row is obtained by applying the same rule to all the cells in the previous row, simultaneously. Time increases downwards.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-132-random.png" alt="Some clusters leave vertical lines.">
<img style="width:100%" src="rule-132.png" alt="Every other cluster leaves a line.">
<img style="width:100%" src="rule-132-test.png" alt="One cluster leaves a single line.">
</div>
<figcaption>Figure 1. Rule 132. Random initial conditions (left), clusters of 1 to 18 cells (center) and a single cluster of unknown length (right).</figcaption>
</figure>

I arrived at this particular choice of initial conditions after looking at the diagram on the left. Starting with a random distribution of black and orange cells, some clusters of contiguous orange cells disappeared after a few iterations, while others gave rise to vertical lines. I wanted to know which clusters would leave a line.

With the clusters arranged in order of increasing size, we can read the answer directly from the diagram. The first cluster leaves a line, the second disappears, the third leaves a line, and so on. We can now take a cluster of arbitrary length, such as the one on the right, and tell that the initial number of orange cells was odd without having counted them.

What information does each cell need to perform this computation?

## Counting two cells at a time

The system I used is an *elementary cellular automaton*. If we denote the state of the \(i\)-th cell at time \(t\) by \(s_i(t)\), with 0 for black and 1 for orange, then

$$
s_i(t+1)=f\big(s_{i-1}(t),s_i(t),s_{i+1}(t)\big).
$$

For the automaton in Figure 1, the function \(f\) is given by the following table. The middle digit in each triplet corresponds to the cell we are updating.

| Neighborhood | 111 | 110 | 101 | 100 | 011 | 010 | 001 | 000 |
|---|---|---|---|---|---|---|---|---|
| Next state | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |

Reading the second row from left to right gives us the binary number \(10000100\), or 132 in decimal. Hence the name *rule 132*.

Only two neighborhoods give rise to an orange cell. In one, the cell is in the interior of a cluster (111). In the other, it is isolated (010). An orange cell at either end of a cluster of two or more cells turns black, and a black cell remains black regardless of the states of its neighbors. This last observation explains why I could separate consecutive clusters by a single black cell and study them independently.

Consider, for example, the last two clusters in the middle panel. After eight iterations, the cluster of 17 cells has been reduced to a single cell and the cluster of 18 to two adjacent cells. At the following iteration, the isolated cell remains orange and the two adjacent cells turn black.

In general, if we start with \(n\) contiguous orange cells surrounded by black cells, after \(\lfloor n/2\rfloor\) iterations the number of orange cells left is

$$
n-2\lfloor n/2\rfloor=n\bmod 2.
$$

I first studied these automata in a course on agent-based modeling at UNAM. In a bottom-up model we specify how individual agents interact and study the properties that emerge at a larger scale (Railsback and Grimm, 2019; Aziz-Alaoui and Bertelle, 2009). A cell in the interior of the cluster of 17 has exactly the same neighborhood as a cell in the interior of the cluster of 18. The distinction between even and odd appears only as the two ends of each cluster recede towards one another.

## Changing the rule

There are \(2^3=8\) possible neighborhoods. Since we can assign either of two states to each entry in the second row of the table, there are \(2^8=256\) elementary cellular automata.

In my first exploration of these rules I used NetLogo, random initial conditions and periodic boundaries, so that the first and last cells in a row were nearest neighbors. I let each system evolve for up to 200 iterations and grouped the diagrams according to Wolfram’s classification.

For **class 1**, the time it takes to reach a uniform state varies from one rule to another. In the case of rule 0 we can predict this time from its name. All eight entries in the second row of the table are zero, so the entire lattice turns black in one iteration. For rules 40 and 224 we can still distinguish some structure during the first few iterations.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-0.png" alt="Rule 0 turns black immediately.">
<img style="width:100%" src="rule-40.png" alt="Rule 40 approaches a uniform state.">
<img style="width:100%" src="rule-224.png" alt="Rule 224 approaches a uniform state.">
</div>
<figcaption>Figure 2. Class 1. Rules 0, 40 and 224, from left to right.</figcaption>
</figure>

The patterns I encountered most often were those of **class 2**. To follow the evolution of one of these automata, it helps to pick a small region of the initial configuration and read downwards. In Figure 3 we can distinguish structures that persist or alternate between a few configurations.

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-3.png" alt="Alternating states under rule 3.">
<img style="width:100%" src="rule-57.png" alt="Repeating bands under rule 57.">
<img style="width:100%" src="rule-131.png" alt="Persistent patterns under rule 131.">
</div>
<figcaption>Figure 3. Class 2. Rules 3, 57 and 131, from left to right.</figcaption>
</figure>

I found it more difficult to distinguish between the following two classes. In the diagrams I grouped under **class 3**, I could identify the same shapes several times, particularly the triangles in rules 18 and 22. What I could not identify was a period after which the entire row repeated itself.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-18.png" alt="Rule 18 under random initial conditions.">
<img style="width:100%" src="rule-22.png" alt="Irregular triangles under rule 22.">
<img style="width:100%" src="rule-105.png" alt="Rule 105 under random initial conditions.">
<img style="width:100%" src="rule-150.png" alt="Rule 150 under random initial conditions.">
</div>
<figcaption>Figure 4. Class 3. Rules 18 and 22 above, 105 and 150 below, from left to right.</figcaption>
</figure>

For **class 4**, what caught my attention was the orientation of the structures. In rules 110 and 169, structures of quite different sizes follow the same vertical and diagonal directions. In this respect they reminded me of the repetitive patterns of class 2.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-110.png" alt="Diagonal structures under rule 110.">
<img style="width:100%" src="rule-169.png" alt="Oriented structures under rule 169.">
</div>
<figcaption>Figure 5. Class 4. Rules 110 (left) and 169 (right).</figcaption>
</figure>

There is a qualification to this classification that becomes particularly apparent with rule 22. If we start with a single active cell at the center of the lattice, we obtain a structure resembling the Sierpiński triangle. The same rule produced the upper right panel of Figure 4 (see also Martínez et al.). When we start with several active cells, the regions they influence eventually overlap. From then on, the evolution of each region depends on what happened in the neighboring ones.

## Changing a single cell

To study the dependence on initial conditions, I chose two of the rules in Figure 4, 105 and 150. For each rule I saved the initial random configuration, ran the simulation and then went back to the initial row and changed the cell at \(x=-77\) from black to orange. I ran the simulation again, keeping everything else fixed.

It is surprisingly difficult to follow the effect of this change by comparing the first two columns of Figure 6. In the third column I plotted the difference between the two diagrams, cell by cell,

$$
d_i(t)=\left|s_i(t)-\tilde{s}_i(t)\right|.
$$

<figure>
<div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-105-original.png" alt="Rule 105 with the initial random configuration.">
<img style="width:100%" src="rule-105-changed.png" alt="Rule 105 after changing one initial cell.">
<img style="width:100%" src="rule-105-diff.png" alt="Differences between the two runs of rule 105.">
<img style="width:100%" src="rule-150-original.png" alt="Rule 150 with the initial random configuration.">
<img style="width:100%" src="rule-150-changed.png" alt="Rule 150 after changing one initial cell.">
<img style="width:100%" src="rule-150-diff.png" alt="Differences between the two runs of rule 150.">
</div>
<figcaption>Figure 6. Evolution of a single-cell perturbation for rules 105 (top) and 150 (bottom). From left to right, the unperturbed system, the perturbed system and their difference. In the last column, orange cells correspond to different states and black cells to identical states.</figcaption>
</figure>

Notice how early orange cells appear on the right-hand side of the difference diagrams. The cell I had modified was quite far to the left. With periodic boundaries, however, this placed it very close to the right edge of the diagram as well. A change can propagate at most one lattice spacing per iteration in either direction.

I had chosen these two rules to investigate whether the irregular patterns I observed were chaotic. The experiment showed that a perturbation initially confined to a single cell could spread over the lattice. The question of aperiodicity was more difficult to address from the diagrams alone.

In the terminology of iterated functions, the orbit of the automaton is the sequence of rows in the diagram (Feldman, 2012). For a lattice of \(N\) binary cells there are only \(2^N\) distinct rows. Eventually a row must repeat itself, and since the rule is deterministic, so must every row that follows it. Thus, even for the two diagrams in Figure 6, the orbit on a finite lattice is eventually periodic. We may simply have stopped the simulation before observing a recurrence.

## Which cell is orange?

For rule 30, much of the irregularity observed with random initial conditions is also apparent when we start with a simple, fixed configuration.

<figure>
<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px">
<img style="width:100%" src="rule-30-random.png" alt="Rule 30 with a random initial configuration.">
<img style="width:100%" src="rule-30-fixed.png" alt="Rule 30 with a fixed initial configuration.">
</div>
<figcaption>Figure 7. Rule 30. Random (left) and fixed (right) initial conditions.</figcaption>
</figure>

There is a convenient way of describing this rule. Look first at the cell and its right neighbor. If both are black, copy the state of the left neighbor. In any other case, take the opposite state. Denoting the states of the three cells, from left to right, by \(a,b,c\), we can write the rule in the form given by Gage, Laub and McGarry,

$$
f(a,b,c)=(a+b+c+bc)\bmod 2.
$$

The order in which we read the three cells matters. For example, the neighborhoods 110 and 011 both contain two orange cells. Under rule 30, the central cell turns black in the first case and remains orange in the second.

This distinction becomes useful if we want to extend the model to three states, say black, gray and white, represented by 0, 1 and 2. Keeping the same two nearest neighbors, we now have \(3^3=27\) possible neighborhoods and three choices for each entry in the table. Adding a single state increases the number of rules from 256 to

$$
3^{27}=7\,625\,597\,484\,987.
$$

Suppose we specify only the average of the three states. Their sum takes integer values from 0 to 6, so there are seven possible averages. We are left with \(3^7=2,187\) *totalistic* rules.

What do we lose by taking the average? Consider again the isolated orange cell in Figure 1. Its neighborhood, 010, has exactly the same average as 100. In the first case rule 132 preserves the orange cell. In the second the cell immediately to its right stays black. A rule that uses only the average would have to assign the same state to both cells.

The vertical lines that allowed us to read off the parity of each cluster depend on this distinction. We can dispense with knowing which end of the cluster a cell belongs to, since both ends recede in exactly the same way. We do need to distinguish the cell we are updating from its neighbors.

## References

- Aziz-Alaoui, M. and Bertelle, C. (2009). *From System Complexity to Emergent Properties*. Springer.
- Feldman, D. (2012). *Chaos and Fractals: An Elementary Introduction*.
- Gage, D., Laub, E. and McGarry, B. [Cellular Automata: Is Rule 30 Random?](https://legacy.cs.indiana.edu/~dgerman/2005midwestNKSconference/dgelbm.pdf)
- Martínez, G. J., Adamatzky, A., Hoffmann, R., Désérable, D. and Zelinka, I. [On Patterns and Dynamics of Rule 22 Cellular Automaton](https://content.wolfram.com/uploads/sites/13/2019/06/28-2-1.pdf). *Complex Systems*, 28(2).
- Railsback, S. F. and Grimm, V. (2019). *Agent-Based and Individual-Based Modeling: A Practical Introduction*. 2nd ed. Princeton University Press.

---

*Based on simulations I performed in 2023 for the course Modelación y simulación computacional basada en agentes at the Facultad de Ciencias, Universidad Nacional Autónoma de México.*
