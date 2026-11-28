# The five-color triangle threshold from 47 vertices

How many edges force a triangle in a graph that needs at least five colors?
For every $n\ge 47$, the least such edge count in an $n$-vertex simple graph is

$$f_5(n)=\left\lfloor\frac{(n-6)^2}{4}\right\rfloor+6.$$

At 47 vertices, a triangle-free graph can need five colors and have **425 edges**.
Every graph on 47 vertices needing at least five colors and having **426 edges**
or more contains a triangle.

Kenta Kitamura proved the formula for $n\ge 80$. This result extends it to the
33 orders from 47 through 79. Erdős’s question for general chromatic numbers
and orders remains open.
[Problem background](../../problems/erdos-1011-five-color/) · [Kitamura’s theorem](https://github.com/KitaKen1/erdos-1011-lean/blob/c1a089df40579aa3cb1dc3f22c588834691d7176/lean-r5/R5Kernel/Final.lean#L6)

## Read the proof

The lower bound comes from duplicating vertices in a triangle-free five-chromatic
graph. For the upper bound, the proof picks an edge of an extremal graph,
uses its endpoints’ neighbourhoods to reduce to small cases, and bounds the
remaining edges. [Mathematical proof](PROOF.md) · [Lean formalization and build instructions](FORMALIZATION.md)

Prabhav Agrawal directed the project and maintains the extension. OpenAI Codex
developed the Lean proof and finite certificates, building on Kitamura’s
extremal reduction and support bounds. The graph construction and threshold
definition use work from Formal Conjectures. [Source attributions](../../lean/erdos-1011-five-color/NOTICE) · [Full catalog](../../CONTENTS.md)
