# Resolution of Question 17 (`q:radicals`) on Radicals and Combinatorial Detectability in Evolution Algebras

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542749.svg)](https://doi.org/10.5281/zenodo.25542749)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20857%20(PR%20%235020)-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5020)

This package provides a complete, characteristic-free, machine-checked Lean 4 resolution of **Question 17 (`q:radicals`)** from I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"* (`arXiv:2610.22248`, October 2026).

## Problem Statement

> **Question 17 (`q:radicals`, Radicals and combinatorial detectability):** Which algebraic properties of a non-perfect evolution algebra (semiprimeness, primeness, regularity, existence of non-trivial radicals) can be read off from a single natural basis, which from the family of all graphs, and which from neither?

## Summary of Complete Resolution

Over an arbitrary field $`K`$ (with $`\operatorname{char}(K) \neq 2`$ for the 4-dimensional triple $`(A_1, A_2, A_3)`$, and $`\operatorname{char}(K) \neq 2, 3`$ for the 5-dimensional non-perfect pair $`(B_1, B_2)`$), the combinatorial detectability hierarchy for finite-dimensional evolution $`K`$-algebras is completely determined:

| Algebraic Property | Single Natural Basis $`\Gamma(A, B)`$ | Family of All Graphs $`\mathcal{G}(A)`$ | Classification |
| :--- | :---: | :---: | :--- |
| Zero annihilator ($`\operatorname{Ann}(A) = 0`$) | Yes (no sinks) | Yes | **Single natural basis** |
| Non-trivial absorption radical ($`\operatorname{rad}_{\mathrm{abs}}(A) \neq 0`$) | Yes (at least one sink) | Yes | **Single natural basis** |
| von Neumann regularity ($`\forall x, \exists y, (xy)x = x`$) | Yes (isolated loops only) | Yes | **Single natural basis** |
| Unitality ($`\exists u, \forall x, xu = x`$) | Yes (isolated loops only) | Yes | **Single natural basis** |
| Perfection / regularity ($`A^2 = A`$) | No | No | **Neither** |
| Semiprimeness ($`\forall I \trianglelefteq A, I^2 = 0 \implies I = 0`$) | No | No | **Neither** |
| Primeness ($`\forall I, J \trianglelefteq A, IJ = 0 \implies I=0 \lor J=0`$) | No | No | **Neither** |
| Non-trivial Baer/prime radical ($`\operatorname{Rad}_{\mathrm{prime}}(A) \neq 0`$) | No | No | **Neither** |
| Solvability / non-zero solvable ideal | No | No | **Neither** |
| Existence of non-zero nilpotent (square-zero) ideal | No | No | **Neither** |
| Non-trivial reductive radical ($`\mathfrak{M}(A) \neq 0`$, strictly among non-perfect algebras) | No | No | **Neither** |

## Main Constructions

1. **4-dimensional triple $`(A_1, A_2, A_3)`$ over every field $`K`$ with $`\operatorname{char}(K) \neq 2`$:**
   All three algebras have the exact same singleton family of all graphs $`\mathcal{G}(A_1) = \mathcal{G}(A_2) = \mathcal{G}(A_3) = \{[K_4^\circ]\}`$, where $`K_4^\circ`$ is the complete directed graph with loops on $`4`$ vertices:
   - $`A_1`$ (non-perfect, $`\dim A_1^2 = 2`$): $`e_0^2 = u_1`$, $`e_1^2 = -u_1`$, $`e_2^2 = w_1`$, $`e_3^2 = -w_1`$ with $`u_1 = (1,1,1,1)`$ and $`w_1 = (1,1,-1,-1)`$. Satisfies $`(A_1^2)^2 = 0`$: not semiprime, not prime, solvable of index $`2`$, non-trivial prime/nilpotent/solvable radical.
   - $`A_2`$ (non-perfect, $`\dim A_2^2 = 2`$): $`e_0^2 = u_2`$, $`e_1^2 = -u_2`$, $`e_2^2 = w_2`$, $`e_3^2 = -w_2`$ with $`u_2 = (1,1,1,1)`$ and $`w_2 = (1,-1,1,-1)`$. Prime (hence semiprime), trivial prime radical, and every non-zero ideal contains the non-zero idempotent $`v = (2^{-1}, 0, 2^{-1}, 0)`$ (so no non-zero ideal is solvable).
   - $`A_3`$ (perfect, $`\dim A_3^2 = 4`$): structure matrix $`\Omega_{A_3}`$ with $`1`$ everywhere except $`-1`$ at $`(1,1), (2,2), (3,3)`$. Perfect, with unique natural basis up to permutation and scaling.

2. **5-dimensional non-perfect pair $`(B_1, B_2)`$ over every field $`K`$ with $`\operatorname{char}(K) \neq 2, 3`$:**
   Both $`B_1 = A_3 \oplus K e_5`$ and $`B_2 = C_2 \oplus K e_5`$ (with $`e_5^2 = 0`$ and $`C_2`$ having columns $`(1,1,1,1), (1,-1,1,1), (3,1,3,3), (1,1,-1,1)`$) are non-perfect and share the exact same $`5`$-element family of all graphs $`\mathcal{G}(B_1) = \mathcal{G}(B_2) = \{[K_4^\circ \sqcup \{5\} + k \text{ edges to } 5] : 0 \le k \le 4\}`$, while $`\mathfrak{M}(B_1) = 0`$ and $`\mathfrak{M}(B_2) \neq 0`$.

## Files

- `Question17RadicalsDetectability.lean`: Self-contained pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization culminating in `EvoQ17.question17_complete_resolution`.
- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable Python 3 stdlib-only verification script (algebraic checks over $`\mathbb{Q}`$ and $`\mathbb{F}_p`$, static hygiene audit, and Lean 4 compilation + axiom check).
- `REPORT.md`: Detailed mathematical and formalization report.

## Verification

Run:

```bash
python3 verify_all.py
```

Expected output ends with `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542749](https://doi.org/10.5281/zenodo.25542749)
- **Concept DOI (all versions):** [10.5281/zenodo.25542748](https://doi.org/10.5281/zenodo.25542748)
- **Zenodo Record:** https://zenodo.org/record/25542749
