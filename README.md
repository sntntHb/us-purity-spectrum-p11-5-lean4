# Non-Existence of a Topological Spectrum for Uniform $S$-Purity (`FORM-20821`, Problem 11.5, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543389.svg)](https://doi.org/10.5281/zenodo.25543389)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](USPuritySpectrum.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4995](https://img.shields.io/badge/Unsolved%20Science-PR%20%234995-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4995)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) negative resolution of the third and final part of **Problem 11.5 (A Spectrum for Uniform $S$-Purity)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, *Scholars Journal of Physics, Mathematics and Statistics* 13(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002` (catalog ID `FORM-20821`).

## Target Open Problem (Problem 11.5, Third Part)

> Is there a topological space whose closed subsets correspond to the classes closed under products, direct limits and $u$-$S$-pure submodules?

(The first two parts of Problem 11.5 — the theory of $u$-$S$-pure-injective modules and non-existence of $u$-$S$-pure-injective preenvelopes/envelopes — were resolved separately in [sntntHb/us-pure-injective-envelopes-p11-5-lean4](https://github.com/sntntHb/us-pure-injective-envelopes-p11-5-lean4) / PR `#4992`; this work completes Problem 11.5 by resolving its third, Ziegler-spectrum part.)

## Main Result

**Theorem (Negative Resolution).** Over the bivariate polynomial ring $R = \mathbb{Z}[x, y]$ (a Noetherian UFD of characteristic $0$) with the multiplicative subset $S = \{1, x, x^2, \dots\}$ consisting entirely of non-zero-divisors ($0 \notin S$), the poset $`(\mathcal{L}_{uS}(R), \subseteq)`$ of classes of $R$-modules closed under isomorphism, arbitrary direct products, arbitrary direct limits, and $u$-$S$-pure submodules is **not distributive** (`not_distributive_USDefClass`).

Consequently, there does **not** exist any topological space $X$ (in any universe) whose poset of closed subsets $(\mathrm{Cl}(X), \subseteq)$ is order-isomorphic (`no_topological_spectrum_for_uS_purity`) — or order-anti-isomorphic (`no_anti_topological_spectrum_for_uS_purity`) — to $`(\mathcal{L}_{uS}(R), \subseteq)`$. In particular, no closed subset of the Ziegler spectrum $`\mathrm{Zg}_R`$ (such as the one produced by Schlegel's correspondence) can serve as the spectrum for uniform $S$-purity.

## Proof Sketch

1. Define three $u$-$S$-definable classes of $R$-modules:
   - $\mathcal{A} = \{ M : \forall m \in M,\ x m = 0 \iff y m = 0 \}$,
   - $\mathcal{B} = \{ M : \forall m \in M,\ x m = 0 \}$,
   - $\mathcal{C} = \{ M : \forall m \in M,\ y m = 0 \}$.
   Each is closed under isomorphism, arbitrary direct products, arbitrary direct limits, and all submodules (hence all $u$-$S$-pure submodules).
2. Their pairwise intersections with $\mathcal{A}$ coincide:

   $$\mathcal{A} \cap \mathcal{B} = \mathcal{A} \cap \mathcal{C} = \mathcal{K} := \{ M : \forall m \in M,\ x m = 0 \land y m = 0 \}.$$

3. Consider the finitely generated modules $`M_0 = R/(x^2, xy, y^2)`$, $`B_0 = R/(x, y^2)`$, $`C_0 = R/(y, x^2)`$, and $`Q_0 = R/(x, y)`$, with the short exact sequence:

   $$0 \longrightarrow M_0 \xrightarrow{\ \iota\ } B_0 \oplus C_0 \xrightarrow{\ \pi\ } Q_0 \longrightarrow 0.$$

   Because $x^2 \in S$ annihilates $`M_0`$, $`B_0 \oplus C_0`$, and $`Q_0`$, the tensored sequence $`0 \to N \otimes_R M_0 \to N \otimes_R (B_0 \oplus C_0) \to N \otimes_R Q_0 \to 0`$ is uniformly $x^2$-exact for every $R$-module $N$. Hence $\iota$ is a $u$-$S$-pure monomorphism (`iota_isUSPure`), even though $\iota$ is not Cohn-pure (`iota_not_equationally_pure`).
4. Since $`B_0 \in \mathcal{B}`$ and $`C_0 \in \mathcal{C}`$, every upper bound $`\mathcal{U} \in \mathcal{L}_{uS}(R)`$ of $\mathcal{B}$ and $\mathcal{C}$ contains $`B_0 \oplus C_0`$ (by product closure) and therefore contains $`M_0`$ (by $u$-$S$-pure submodule closure).
5. On the other hand, $`M_0 \in \mathcal{A}`$ (since $x(a + bx + cy) = ax = 0 \iff a = 0 \iff y(a + bx + cy) = ay = 0$), while $`M_0 \notin \mathcal{K}`$ (since $x \cdot 1 = x \neq 0$ in $`M_0`$).
6. Hence $\mathcal{A} \cap (\mathcal{B} \vee \mathcal{C}) \neq (\mathcal{A} \cap \mathcal{B}) \vee (\mathcal{A} \cap \mathcal{C}) = \mathcal{K}$. Since the lattice of closed subsets (and of open subsets) of any topological space is distributive, no topological space can represent $`\mathcal{L}_{uS}(R)`$.

## Repository Contents

- [`USPuritySpectrum.lean`](USPuritySpectrum.lean): Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 1,839 lines, zero external imports, zero custom axioms) formalization from first principles, including commutative rings, modules, direct products, direct limits, tensor products, $u$-$S$-pure monomorphisms, topological spaces, and the main non-existence theorems.
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only verification script performing independent algebraic checks, hygiene checks, and live Lean 4 compilation.
- [`REPORT.md`](REPORT.md): Detailed technical report with theorem inventory, axiom audit, and literature novelty check.
- [`LICENSE`](LICENSE): MIT License.

## Reproduction

```bash
lean USPuritySpectrum.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543389](https://doi.org/10.5281/zenodo.25543389)
- **Concept DOI (all versions):** [10.5281/zenodo.25543388](https://doi.org/10.5281/zenodo.25543388)
- **Zenodo Record:** https://zenodo.org/record/25543389
