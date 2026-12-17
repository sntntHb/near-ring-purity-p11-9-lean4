# Purity for Near-Ring Modules (Pandey & Pandey 2026, Problem 11.9)

[![Verify Lean 4](https://github.com/sntntHb/near-ring-purity-p11-9-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/near-ring-purity-p11-9-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311522.svg)](https://doi.org/10.5281/zenodo.25311522)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234985-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4985)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization and independent Python verification of **Open Problem 11.9 (Purity for Near-Ring Modules)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, Scholars Journal of Physics, Mathematics and Statistics **13**(10) (2026), 331–349. DOI: `https://doi.org/10.36347/sjpms.2026.v13i10.002`.

## Problem Statement (Section 11, Problem 11.9, p. 345)

> Develop a theory of purity for modules over a zero-symmetric near-ring $N$ (that is, for $N$-groups). In particular, find the near-rings over which every $N$-subgroup of every $N$-group is pure, as in Fieldhouse's theorem, and relate pure $N$-ideals to the prime notions of Section 9.2.

## Main Formalized Results (`NearRingPurity.lean`)

1. **Universal-Algebraic Theory of Purity for $N$-Groups (Sections 1–2):**
   - Exact inductive term syntax `NTerm N k r` and positive-primitive purity `IsPPPure` (analogue of (P3)) together with homomorphic purity `IsHomPure` (analogue of (P2)) for unital zero-symmetric $N$-groups.
   - `retract_isPPPure`, `isPPPure_trans`, `isPPPure_of_le_of_isPPPure`: retracts are pp-pure; pp-purity is transitive and descends to intermediate $N$-subgroups.
   - `isPPPure_rd_pure`: every pp-pure $N$-subgroup $H \le_N \Gamma$ satisfies $H \cap n\Gamma = nH$ for all $n \in N$.
   - `isPPPure_right_s_unital` and `isPPPure_ideal_inter_eq_mul`: every pp-pure $N$-subgroup $H$ of ${}_N N$ is right $s$-unital ($\forall h \in H, \exists u \in H, hu = h$, hence $H^2 = H$) and satisfies $I \cap H = IH$ for every right $N$-subset $I$ of $N$.

2. **Exact Separation of (P2) and (P3) for $N$-Ideals (Section 3):**
   - `K4_isSplitNIdeal`, `splitNIdeal_isHomPure`, `K4_not_isPPPure`: over the 4-element commutative Boolean ring $B_4 = \mathbb{F}_2 \times \mathbb{F}_2$, the 4-element abelian twisted $B_4$-group $\Gamma_4$ has a 2-element **split** $B_4$-ideal $K_4 \trianglelefteq \Gamma_4$ that satisfies (P2) for all test $B_4$-groups yet **fails** pp-purity (P3) on the single equation $e_1(x+y) - e_1(x) - e_1(y) = a$.

3. **Near-Ring Fieldhouse Theorem and Obstructions (Section 4):**
   - `all_NSubgroups_pure_implies_VNR`: for **any** zero-symmetric right near-ring $N$ with $1$, if every $N$-subgroup of ${}_N N$ is pp-pure, then $N$ is von Neumann regular ($\forall n \in N, \exists a \in N, nan = n$).
   - `card_le_two_implies_all_NSubgroups_pure`: if $|N| \le 2$ (i.e., $N \cong \{0\}$ or $N \cong \mathbb{F}_2$), then **every** $N$-subgroup of every unital zero-symmetric $N$-group is pp-pure.
   - Three universal obstructions for $|N| \ge 3$:
     - `heisenberg_center_not_isPPPure`: for any field $F$ with $\operatorname{char}(F) \ne 2$, the center $Z(H_3(F))$ is a non-pp-pure $F$-ideal of the unital $F$-group $H_3(F)$.
     - `frobTwist_not_isPPPure`: for any field $F$ with $\operatorname{char}(F) = 2$ and $|F| \ge 4$, $F \times \{0\}$ is a non-pp-pure $F$-subgroup of the Frobenius-twisted $F$-group $\Gamma_{\mathrm{Frob}}(F)$.
     - `K4_not_isPPPure`: $B_4 = \mathbb{F}_2 \times \mathbb{F}_2$ fails pp-purity via $K_4 \trianglelefteq \Gamma_4$.
   - `commRing_fieldhouse_iff` (**Complete Characterization for All Commutative Rings as Near-Rings**): for any commutative ring $R$ with $1$ (finite or infinite, arbitrary characteristic), every $R$-subgroup of every unital zero-symmetric $R$-group is pp-pure **if and only if** $|R| \le 2$ (i.e., $R \cong \{0\}$ or $R \cong \mathbb{F}_2$).
   - `M0Z3_H3Z3_not_isPPPure`: even over the genuine non-ring von Neumann regular zero-symmetric near-ring $M_0(\mathbb{Z}_3)$ (order $9$, non-left-distributive), the center $Z(H_3(\mathbb{F}_3))$ fails pp-purity in $H_3(\mathbb{F}_3)$.

4. **Pure $N$-Ideals and the Prime Notions of Section 9.2 (Section 5):**
   - Formal definitions of $0$-prime, $3$-prime, completely prime, and equiprime ideals (`IsZeroPrime`, `IsThreePrime`, `IsCompletelyPrime`, `IsEquiprime`) and their hierarchy (`equiprime_implies_threePrime`, `completelyPrime_implies_threePrime`, `threePrime_implies_zeroPrime`).
   - `pure_ideal_zeroPrime_inter` and `all_ideals_pure_zeroPrime_iff_meetIrreducible`: when every two-sided ideal of $N$ is pp-pure in ${}_N N$, every ideal is idempotent ($I^2 = I$), $I \cap J = IJ$, and an ideal $Q$ is $0$-prime if and only if $Q$ is meet-irreducible in the ideal lattice.
   - `all_NSubgroups_pure_implies_threeSemiprime`: if every $N$-subgroup of ${}_N N$ is pp-pure, then $N$ is $3$-semiprime ($\forall a, aNa = \{0\} \implies a = 0$).
   - `leftDistrib_domain_pure_ideals_trivial`: over a left-distributive zero-symmetric near-ring with $1$ and completely prime $(0)$, the only pp-pure two-sided ideals are $\{0\}$ and $N$.
   - `B4_pure_equiprime_completelyPrime` and `M0Z3_zero_pure_equiprime_not_cprime`: explicit witnesses of a proper nonzero ideal simultaneously pp-pure, equiprime, and completely prime (in $B_4$), and a pp-pure equiprime ideal that is not completely prime (in $M_0(\mathbb{Z}_3)$).

## Honest Scope Note

While the foundations of pp-purity for $N$-groups, the exact separation of (P2) and (P3) for $N$-ideals, the prime-ideal relationships of Section 9.2, the VNR necessity for all near-rings, the $|N| \le 2$ sufficiency, the non-ring VNR obstruction $M_0(\mathbb{Z}_3)$, and the **complete** Fieldhouse characterization for all commutative rings as near-rings ($|R| \le 2$) are proved in full generality, the unrestricted Fieldhouse conjecture ($|N| \le 2$ for arbitrary non-commutative / non-distributive zero-symmetric near-rings with $1$, such as $M_0(S_3)$ or infinite non-distributive near-rings of characteristic $2$) remains open.

## Verification

```bash
lean NearRingPurity.lean
python3 verify_all.py
```

`NearRingPurity.lean` compiles with exit code `0`, zero warnings, zero custom axioms (standard axioms `[propext, Classical.choice, Quot.sound]` only), and zero external imports under Lean `v4.36.0`.
