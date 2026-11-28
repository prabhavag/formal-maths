# Erdős #1011 · How many edges force a triangle?

Fix a number of vertices $n$ and a chromatic-number bound $r$. The chromatic
number of a graph is the fewest colours needed to colour its vertices so
that adjacent vertices have different colours. Erdős asked for the least
nonnegative integer $f_r(n)$ such that every simple graph on $n$ vertices
with chromatic number at least $r$ and at least $f_r(n)$ edges contains a
triangle. **The general problem is open.** [Erdős Problems #1011](https://www.erdosproblems.com/1011)

One way to find the threshold is to count edges in graphs that avoid triangles.
If there is a triangle-free graph on $n$ vertices with chromatic number at
least $r$, then $f_r(n)$ is one more than the largest edge count of such a
graph. If there is no such graph, the guarantee already holds at zero edges
and $f_r(n)=0$. This includes $r>n$, since assigning each vertex its own
colour always gives a colouring with at most $n$ colours.

For example, when $r=2$ and $n\ge 2$, Mantel’s theorem gives
$f_2(n)=\lfloor n^2/4\rfloor+1$. The complete bipartite graph with its
two parts as equal as possible attains one fewer edge. Requiring more colours
changes the maximum, since this construction uses just two.
[Background and known cases](https://www.erdosproblems.com/1011)

## Results in this collection

| Result | Scope | Proof |
| --- | --- | --- |
| [The five-colour triangle threshold](../../results/erdos-1011-five-colour/README.md) | Exact $f_5(n)$ for every $n\ge47$, extending Kitamura’s range of $n\ge80$ | [Mathematical proof](../../results/erdos-1011-five-colour/PROOF.md) · [Lean formalization](../../results/erdos-1011-five-colour/FORMALIZATION.md) |

## Source

Paul Erdős, “Some unsolved problems in graph theory and combinatorial
analysis,” *Combinatorial Mathematics and its Applications* (Oxford, 1969),
1971, pp. 97–109. [Problem statement and references](https://www.erdosproblems.com/1011)
