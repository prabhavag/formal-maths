# Catalog of problems and solutions

[Home](README.md) · [Problem statements](problems/) · [Written results](results/) · [Lean sources](lean/)

## Graph theory

### Erdős #1011 · How many edges force a triangle?

Given the number of vertices and a lower bound on the chromatic number, determine the least edge count that guarantees a triangle. The general problem is open. [Problem statement and sources](problems/erdos-1011/)

| Result | Scope | Written solution | Formal verification |
| --- | --- | --- | --- |
| [Sharp five-colour threshold](results/erdos-1011-five-colour/) | All $n \ge 47$. The extension covers orders 47–79, below Kitamura’s bound of 80. | [Extremal construction and upper bound](results/erdos-1011-five-colour/PROOF.md) | [Lean theorem](lean/Erdos1011FiveColour/Solution.lean) · [Build and axiom audit](results/erdos-1011-five-colour/FORMALIZATION.md) |

## Adding to the catalog

A problem gets one page in `problems/`, even if several results address it. Give each result a directory in `results/` for its statement and scope, written proof, and verification notes. Keep its Lean sources, toolchain, Lake files, and verification metadata together in a project directory under `lean/`. Link the result from its problem page and from the catalog so readers can find every solution to the same question.
