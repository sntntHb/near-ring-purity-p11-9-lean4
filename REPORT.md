# Technical Report — FORM-20821 Part 3 (Pandey & Pandey 2026, Open Problem 11.9)

- **Target Paper:** R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, Scholars Journal of Physics, Mathematics and Statistics **13**(10) (2026), 331–349. DOI: `https://doi.org/10.36347/sjpms.2026.v13i10.002`.
- **Selected Open Problem:** **Problem 11.9 (Purity for Near-Ring Modules)**, Section 11, p. 345 — strictly disjoint from excluded Problems 11.1, 11.2 (second part), and 11.10.
- **Prior Literature Check (through December 2026):** Web search confirms zero prior proof, disproof, or theory of positive-primitive purity for near-ring $N$-groups.
- **Status:** `SOLVED_PART` (substantial core resolution with complete formalization; the general non-commutative/non-distributive case of the Fieldhouse classification for arbitrary zero-symmetric near-rings with $1$ is cleanly isolated as a remaining open conjecture).

## Exact Theorems Formalized in `NearRingPurity.lean`

- **File:** `NearRingPurity.lean` (~2,670 lines, Lean `v4.36.0`, `Init`-only, zero external imports, zero macros/elab, zero banned tokens).
- **Compile Time:** ~46.4 seconds (`lean NearRingPurity.lean`, exit code `0`, zero warnings).
- **Axioms (`#print axioms`):** Only standard axioms `[propext, Classical.choice, Quot.sound]` (with many structural theorems using zero axioms at all).

| Theorem | Summary | Axioms |
| :--- | :--- | :--- |
| `retract_isPPPure` | Every $N$-group retract is pp-pure | `[Quot.sound]` |
| `isPPPure_rd_pure` | pp-pure $H \le_N \Gamma \implies H \cap n\Gamma = nH$ | none |
| `isPPPure_right_s_unital` | pp-pure $H \le_N {}_N N \implies \forall h \in H, \exists u \in H, hu = h$ | none |
| `isPPPure_ideal_inter_eq_mul` | pp-pure $H \le_N {}_N N \implies I \cap H = IH$ for right $N$-subsets $I$ | none |
| `K4_isSplitNIdeal` / `K4_not_isPPPure` | Split (hence (P2)-pure) $B_4$-ideal $K_4 \trianglelefteq \Gamma_4$ fails (P3) | none |
| `all_NSubgroups_pure_implies_VNR` | Every $N$-subgroup of ${}_N N$ pp-pure $\implies N$ is von Neumann regular | none |
| `card_le_two_implies_all_NSubgroups_pure` | $|N| \le 2 \implies$ every $N$-subgroup of every unital $N$-group is pp-pure | `[propext, Classical.choice, Quot.sound]` |
| `heisenberg_center_not_isPPPure` | For any field $F$ with $\operatorname{char}(F) \ne 2$, $Z(H_3(F))$ is not pp-pure | `[propext]` |
| `frobTwist_not_isPPPure` | For any field $F$ with $\operatorname{char}(F) = 2, |F| \ge 4$, $F \times \{0\}$ is not pp-pure | `[propext, Classical.choice, Quot.sound]` |
| `commRing_fieldhouse_iff` | For any commutative ring $R$ with $1$: all $R$-subgroups of all unital $R$-groups are pp-pure $\iff |R| \le 2$ | `[propext, Classical.choice, Quot.sound]` |
| `M0Z3_H3Z3_not_isPPPure` | Non-ring VNR near-ring $M_0(\mathbb{Z}_3)$ has non-pp-pure $Z(H_3(\mathbb{F}_3))$ | `[propext, Quot.sound]` |
| `equiprime_implies_threePrime` | Every equiprime ideal is $3$-prime (and `3-prime -> 0-prime`, `c-prime -> 3-prime`) | `[propext, Classical.choice, Quot.sound]` |
| `all_ideals_pure_zeroPrime_iff_meetIrreducible` | All ideals pp-pure $\implies I^2 = I$, $I \cap J = IJ$, and $0$-prime $\iff$ meet-irreducible | none |
| `all_NSubgroups_pure_implies_threeSemiprime` | All $N$-subgroups of ${}_N N$ pp-pure $\implies N$ is $3$-semiprime | none |
| `leftDistrib_domain_pure_ideals_trivial` | Left-distributive domain $\implies$ only pp-pure ideals are $\{0\}$ and $N$ | `[propext, Classical.choice, Quot.sound]` |
| `B4_pure_equiprime_completelyPrime` | Proper nonzero pp-pure, equiprime, completely prime ideal in $B_4$ | `[propext, Quot.sound]` |
| `M0Z3_zero_pure_equiprime_not_cprime` | $(0) \trianglelefteq M_0(\mathbb{Z}_3)$ is pp-pure, equiprime, and not completely prime | `[propext, Classical.choice, Quot.sound]` |

## What Remains Open

In the variety of all unital zero-symmetric $N$-groups over a zero-symmetric right near-ring $N$ with $1$, we proved that $|N| \le 2$ is necessary and sufficient for every commutative ring $R$ with $1$ (contrasting sharply with classical module theory where all von Neumann regular rings satisfy Fieldhouse's theorem), and also refuted $M_0(\mathbb{Z}_3)$ (a genuine non-ring VNR near-ring). Whether $|N| \le 2$ is necessary for *every* non-commutative or non-distributive zero-symmetric right near-ring $N$ with $1$ (for instance $M_0(S_3)$ or arbitrary infinite non-distributive near-rings of characteristic $2$) remains open.

## Independent Verification

`verify_all.py` (stdlib-only Python) independently verifies all finite algebraic structures, axioms, counterexamples, prime-ideal properties, and static hygiene constraints on all deliverables.
