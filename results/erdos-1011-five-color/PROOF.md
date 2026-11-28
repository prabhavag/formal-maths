# Proof of the five-color triangle threshold

For $n\ge47$, write $B(n)=\lfloor(n-6)^2/4\rfloor+5$. We will construct
a triangle-free graph of chromatic number five with $B(n)$ edges and prove
that every triangle-free graph of chromatic number at least five has at most
$B(n)$ edges. Together these statements give $f_5(n)=B(n)+1$.
[General problem](../../problems/erdos-1011-five-color/README.md) · [Result](README.md)

## Construct a graph attaining the bound

Start with a pentagon and apply the Mycielski construction twice. Each step
keeps the graph triangle-free and increases its chromatic number by one. The
resulting graph has 23 vertices and 71 edges. It contains adjacent vertices
$u,v$ of degrees 11 and 6. Add $x$ copies of $u$ and $y$ copies of $v$,
joining two vertices exactly when their originals are adjacent. A triangle
would project onto a triangle in the original graph. Its five-coloring
extends to the copies, and the original graph still requires five colors.
[Construction and degree counts](../../lean/erdos-1011-five-color/Proof/Lower.lean)

The graph has $n=23+x+y$ vertices. Each copy of $u$ adds 11 edges to the
original graph, each copy of $v$ adds 6, and there are $xy$ edges between the
two groups of copies. The total is

$$71+11x+6y+xy=(x+6)(y+11)+5.$$

The two factors sum to $n-6$. Set the first factor to
$\lfloor(n-6)/2\rfloor$ and the second to $\lceil(n-6)/2\rceil$. For
$n\ge47$ both copy counts are nonnegative. The product of the two factors is
$\lfloor(n-6)^2/4\rfloor$, as required. At $n=47$ the factors are 20 and 21. Adding
14 and 10 copies gives $20\cdot21+5=425$ edges.
[Lower-bound witness](../../lean/erdos-1011-five-color/Proof/Lower.lean)

## Reduce a possible counterexample to a small graph

Suppose some triangle-free graph of chromatic number at least five on $n$
vertices has more than $B(n)$ edges. Take graphs in this class with as many
edges as possible. Among all their edges choose an edge $uv$ of largest
combined endpoint degree, and let $H$ be its graph. The neighbourhoods
$N(u)$ and $N(v)$ are disjoint and each is independent, since a triangle
would otherwise result. Let $R$ consist of the vertices in neither
neighbourhood, and write $s=|R|$. The extremal-edge reduction, using
Kitamura’s structural lemmas, yields such an $H,uv$ with $7\le s\le11$.
[Reduction from a counterexample](../../lean/erdos-1011-five-color/Proof/UpperReduction.lean)

For each vertex in either neighbourhood, record its neighbours in $R$ as its
*support*. The support is independent. Two vertices on opposite sides whose
supports intersect cannot be adjacent, because they share a neighbour. The
chosen edge also makes the nonempty supports on each side distinct. Write
$e_R$ for the number of edges inside $R$. Let $q$ be the sum of the support
sizes on both sides minus the number of intersecting cross-side pairs,
rounded up to zero if negative. Counting edges, then balancing the two side
sizes, gives

$$|E(H)|\le |N(u)|\,|N(v)|+e_R+q
          \le \left\lfloor\frac{(n-s)^2}{4}\right\rfloor+e_R+q.$$

The first product counts all possible cross-side edges. The support sizes
count edges into $R$, while each intersection accounts for a missing
cross-side edge. Thus the outstanding calculation involves a graph on at most
eleven vertices and its possible supports.
[Edge-count bound](../../lean/erdos-1011-five-color/Proof/UpperReduction.lean) ·
[Definition of the support surplus](../../lean/erdos-1011-five-color/Vendor/R5Kernel/Parts/M006.lean)

## Bound the residual contribution

For **$47\le n\le75$**, the proof splits on $s$.

- **Seven vertices.** The coloring and support certificates give
  $|E(H)|\le\lfloor(n-7)^2/4\rfloor+21$. This is at most $B(n)$ throughout
  the interval. [Seven-vertex certificate](../../lean/erdos-1011-five-color/Proof/SevenConclusion.lean)
- **Eight vertices.** The residual contains a cycle of length five or seven.
  For a pentagon, the proof classifies the denser graphs and checks explicit
  three-colorings. The cycle and support bounds give $e_R\le11$ and
  $q\le34$. At $n=47$ this gives $\lfloor39^2/4\rfloor+11+34=425$, exactly
  the required bound. The same inequality holds throughout the interval.
  [Classification](../../lean/erdos-1011-five-color/Proof/EightDenseCatalogue.lean) ·
  [Eight-vertex bound](../../lean/erdos-1011-five-color/Proof/From47.lean)
- **Nine through eleven vertices.** Fix an odd cycle in $R$. Edges outside
  it restrict which independent sets can occur as supports. Splitting on
  those edges and applying finite support counts gives the required bound,
  with one additional case at $n=47$ for a ten-vertex residual containing
  a pentagon. In that case the refined estimate gives $e_R+q\le82$ under
  the remaining hypothesis $e_R\le21$. It follows that
  $|E(H)|\le\lfloor37^2/4\rfloor+82=424$ there.
  [Exterior edge cases](../../lean/erdos-1011-five-color/Proof/ExteriorBudget.lean) ·
  [Ten-vertex pentagon](../../lean/erdos-1011-five-color/Proof/TenPentagon.lean)

For **$n\ge76$**, a single inequality suffices. The seven-vertex certificate,
Mantel’s bound on $e_R$, and the checked bounds on $q$ give

$$|E(H)|\le \left\lfloor\frac{(n-s)^2}{4}\right\rfloor+A_s,
\qquad (A_7,A_8,A_9,A_{10},A_{11})=(21,50,103,108,113).$$

For each of the five values of $s$, substituting $n=76+k$ with $k\ge0$ gives
$\lfloor(n-s)^2/4\rfloor+A_s\le B(n)$. Lean checks this arithmetic
inequality for all $k$, as well as the finite certificates in the smaller
orders. [Uniform bound](../../lean/erdos-1011-five-color/Proof/UpperInterval.lean)

Every possible residual therefore contradicts $|E(H)|>B(n)$. The construction
attains $B(n)$, so the first edge count forcing a triangle is $B(n)+1$. In
particular it is **426 at 47 vertices**. [Final theorem](../../lean/erdos-1011-five-color/Proof/From47.lean) ·
[Formalization and verification](FORMALIZATION.md)
