# Checking the five-color threshold in Lean

The theorem `Erdos1011.Five.exact_ge47` gives the least edge count forcing a
triangle for every $n\ge 47$. You can use it after importing
`Erdos1011Ge47`.

```lean
import Erdos1011Ge47

example {n : ℕ} (hn : 47 ≤ n) :
    IsLeast (Erdos1011.thresholds 5 n) ((n - 6) ^ 2 / 4 + 6) :=
  Erdos1011.Five.exact_ge47 hn
```

`thresholds 5 n` contains the edge counts $m$ such that every graph on
`Fin n` with at least $m$ edges and chromatic number at least five contains
a triangle. `IsLeast` expresses both the guarantee and its sharpness.
Natural-number division supplies the floor. [Threshold definition](../../lean/erdos-1011-five-color/Proof/Thresholds.lean) · [Proof of the theorem](../../lean/erdos-1011-five-color/Proof/From47.lean#L143)

## Build and audit

Install elan, then enter the result’s Lake package from the repository root.
Its toolchain selects Lean 4.37.0-rc1 and its manifest pins Mathlib.
[Install elan](https://github.com/leanprover/elan#installation) · [Toolchain](../../lean/erdos-1011-five-color/lean-toolchain) · [Lake manifest](../../lean/erdos-1011-five-color/lake-manifest.json)

```sh
cd lean/erdos-1011-five-color
lake exe cache get
lake --wfail build Solution
lake env lean Erdos1011Ge47.lean
```

The last command checks the theorem’s transitive axioms and prints

```text
R5_KERNEL_PASS Erdos1011.Five.exact_ge47: standard=3, extra=0, sorryAx=0
```

The three axioms are `propext`, `Classical.choice`, and `Quot.sound`. The
audit fails if any further axiom occurs, including a proof placeholder.
[Audit invocation](../../lean/erdos-1011-five-color/Erdos1011Ge47.lean) · [Audit implementation](../../lean/erdos-1011-five-color/Vendor/R5Kernel/Audit.lean)

## Comparator and verification history

The Challenge gives the statement using only Mathlib and leaves its proof as
a placeholder. The Solution proves the same statement by applying
`exact_ge47`. Comparator checks the type and permitted axioms of the selected
Solution declaration, `Erdos1011.Five.sharp_triangle_threshold`.
[Challenge](../../lean/erdos-1011-five-color/Challenge.lean) · [Solution](../../lean/erdos-1011-five-color/Solution.lean) · [Comparator configuration](../../lean/erdos-1011-five-color/comparator.json) · [Formalization metadata](../../lean/erdos-1011-five-color/formalization.yaml)

Palomar registered `Erdos1011.Five.sharp_triangle_threshold` at commit
`6cb08e8` of the original proof repository. Formal Maths preserves that
commit. The standalone package at `7a8a1eb` also passed mechanical preflight.
[Public registry entry, version 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000008) · [Standalone package preflight](https://github.com/prabhavag/formal-maths/actions/runs/46092531031)

[Original Lean 4.33.1 proof](https://github.com/prabhavag/erdos-1011-five-colour/tree/2dfbb57f2387bd73f4f0798330b1c67131d57828) · [Verified Lean 4.37 snapshot](https://github.com/prabhavag/formal-maths/tree/6cb08e892d89f24cc06ef20e1d5664482f6b8277) · [Original preflight](https://github.com/prabhavag/erdos-1011-five-colour/actions/runs/46086622888) · [Original registry verification](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/46088384044) · [Formal Maths preflight](https://github.com/prabhavag/formal-maths/actions/runs/46090910300)

The result page credits the contributors. Kitamura also records the AI
assistance used for his upstream formalization.
[Result and credits](README.md) · [Upstream disclosure](https://github.com/KitaKen1/erdos-1011-lean/blob/c1a089df40579aa3cb1dc3f22c588834691d7176/README.md#ai-usage-disclosure) · [Mathematical proof](PROOF.md) · [Problem background](../../problems/erdos-1011-five-color/) · [Full catalog](../../CONTENTS.md)
