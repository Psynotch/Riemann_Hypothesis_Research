# Riemann Hypothesis — Computational Research

A step-by-step computational investigation of the **Riemann Hypothesis (RH)** using Python, rigorous numerical methods, zero isolation, and reproducibility checks.

This repository documents the progression of the research, from exploring the non-trivial zeros of the Riemann zeta function to conducting large-scale, computer-assisted verification using FLINT and Arb ball arithmetic.

> **Current computational milestone:** Verified 10,142 zero enclosures up to height 10,000, with all 10,142 Hardy Z-function interval sign checks passing.

**Important:** These computations verify a finite region. They do not constitute a proof of the Riemann Hypothesis.

---

## Research objective

The Riemann Hypothesis states that every non-trivial zero of the Riemann zeta function has real part equal to one half:

ζ(s) = 0 ⇒ Re(s) = 1/2

The project investigates the non-trivial zeros numerically and uses rigorous computational techniques to verify increasingly large finite regions of the critical strip.

The computational region covered by the latest session is:

**0 < Re(s) < 1, 10 < |Im(s)| < 10,000**

---

## Repository navigation

The notebooks are arranged in chronological order. Each session builds on the methods and results of earlier sessions.

| Session | Notebook | Main objective |
|---|---|---|
| 01 | `Session1.ipynb` | Initial exploration of the non-trivial zeros |
| 02 | `Session2.ipynb` | Numerical root searches and zero refinement |
| 03 | `Session3_Argument_Principle.ipynb` | Argument principle and contour winding |
| 04 | `Session4_Rigorous_Zero_Counting.ipynb` | Rigorous contour-based zero counting |
| 06 | `Session6_Full_Critical_Strip_Verification.ipynb` | Verification across the full critical strip |
| 05 | `Session5_Individual_Zero_verification.ipynb` | Individual zero verification |
| 07 | `Session7_Extended_Zero_Verification.ipynb` | Extension of verification to height 100 |
| 08 | `Session8_Automated_verification_of_649_zeros.ipynb` | Automated verification up to height 1,000 |
| 09 | `Session9_Automated_Turing_Verification.ipynb` | Automated Turing-method zero isolation |
| 10 | `Session10_Extended_Turing_Verification.ipynb` | Extension of Turing verification to height 5,000 |
| 11 | `Session11_Independent_Reproducibility_Audit.ipynb` | Precision comparisons and reproducibility audit |
| 12 | `Session12_Height_10000_Verification.ipynb` | Extended verification up to height 10,000 |
| 13 | `Session13_One_Sided_Criterion_and_Prime_Sum_Reconstruction.ipynb` | Reconstruction of Alpöge proof reduction layer & Landau criterion |
| 14 | `Session14_Gelfond_Schnirelman_and_Theta_Derivatives.ipynb` | Gelfond–Schnirelman mechanism, CM theta-derivative divisibility, and elementary-divisor loss |
| 15 | `Session15_Twisted_Lattices_Seesaw_and_Determinants.ipynb` | `HeightLe` & `TwistedLattice`, Gram/Hadamard bounds, Kudla seesaw, and Theorem B spanning |
| 16 | `Session16_Behrend_Sparse_Sets_and_Selmer_Congruences.ipynb` | Behrend `IsSparse` tower sets, anticyclotomic Selmer tilting, Ribet clearing, and `L`-value ratios |
| — | [`Alpoege_Proof_Study_Guide.md`](Alpoege_Proof_Study_Guide.md) | Architectural guide to `lsernau/grh-lean` and proof pipeline |
| — | [`docs/Alpoege_58_Step_and_Module_Map.md`](docs/Alpoege_58_Step_and_Module_Map.md) | Complete map of `grh/src/New/*` (306 files) & `Lib/*` (495 files), 15 steps, and 58-op audit |
| — | [`docs/Theorem_ABC_Dependency_Map.md`](docs/Theorem_ABC_Dependency_Map.md) | Exact Lean signatures, core structures, and proof DAGs for Theorems A, B, C, and `star_inequality` |
| — | [`docs/Sessions_01_to_12_Audit_Report.md`](docs/Sessions_01_to_12_Audit_Report.md) | Technical reproducibility, Colab badge, artifact, and independence audit of Sessions 01–12 |

*Session numbering reflects the development history. A session number not listed here is not currently represented by a notebook in this navigation table.*

---

## Session-by-session guide

### Phase 1 — Initial exploration

**Session 01 — Exploring the zeros**

Introduces the Riemann zeta function and investigates its non-trivial zeros using numerical computation.

**Session 02 — Numerical root searches**

Explores two-dimensional numerical root searches in the complex plane, followed by high-precision refinement of candidate roots.

**Session 03 — The argument principle**

Introduces contour integration and the argument principle to investigate how many zeros lie inside a selected region.

**Session 04 — Rigorous zero counting**

Moves beyond ordinary numerical contour sampling by using Arb ball arithmetic to obtain rigorous enclosures and certify the contour calculation.

**Session 05 - Individual_Zero_verification.ipynb**

Focuses on the verification of individual non-trivial zeros, building on the earlier numerical and zero-counting investigations.

### Phase 2 — Expanding the verification region

**Session 06 — Full critical-strip verification**

Extends the zero-counting region to the full critical strip and compares the total zero count with Hardy Z-function sign changes.

**Session 07 — Extension to height 100**

Expands the verification region and checks the corresponding zero count and Hardy Z-function intervals.

### Phase 3 — Automated verification

**Session 08 — Verification up to height 1,000**

Introduces an automated workflow for zero verification.

Reported result:
- 649 zeros counted.
- 649 zero enclosures generated.
- 649 Hardy Z-function interval sign checks passed.
- No unresolved contour subdivisions.

**Session 09 — Automated Turing verification**

Introduces an automated Turing-method workflow using FLINT for zero counting and zero isolation.

**Session 10 — Extension to height 5,000**

Extends the automated verification process.

Reported result:
- 4,520 zero enclosures.
- 4,520 Hardy Z-function interval checks passed.
- No failed checks.

### Phase 4 — Reproducibility and extended verification

**Session 11 — Independent reproducibility audit**

Investigates whether the results remain consistent under different working precisions.

The audit includes:
- Comparison of zero enclosures at 192-bit and 256-bit precision.
- Hardy Z-function sign verification.
- Selected cross-checks using mpmath.
- Certificate CSV reload and integrity checks.

**Session 12 — Verification up to height 10,000**

The latest computational milestone.

Reported results:

| Measurement | Result |
|---|---:|
| Zero count at height 1,000 | 649 |
| Zero count at height 5,000 | 4,520 |
| Zero count at height 10,000 | 10,142 |
| Zero enclosures generated | 10,142 |
| Enclosures consistent across precisions | 10,142 / 10,142 |
| Hardy Z interval checks passed | 10,142 / 10,142 |
| Selected mpmath sign cross-checks | 18 / 18 |
| Failed Hardy Z checks | 0 |

The session also exports a CSV certificate containing the zero-enclosure data.

### Phase 5 — Investigating and reconstructing the Alpöge–Claude Lean proof

**Study Guide — [`Alpoege_Proof_Study_Guide.md`](Alpoege_Proof_Study_Guide.md)**

Maps the Lean 4 formalization in [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) (`grh/` and `grh-compact/`), its trust boundary (`Statements.lean`, `Main.lean`, and standard axioms), the four-layer pipeline from `star_inequality` and **Theorems A, B, C** down to `New.grh`, and a roadmap for independent reconstruction.

**Session 13 — One-sided criterion and prime-sum reconstruction**

Independently reconstructs and tests Layer 1 (`New/Reduction/`) in Python:
- Verifies the inert-prime splitting law for $q_0 = 18{,}480$ ($d_0 = 9{,}239$) and small test parameters.
- Computes $\lambda_{d,q}(n)$, $G_q(1)$ (to $\sim 10^{-14}$ via block Euler–Maclaurin), and $R_q(x) = O(x^{-1/2})$ up to $x = 500{,}000$ for $q \in \{1, 8\}$.
- Numerically checks the Laplace transform identity for $R_q(e^v)$ and simulates Landau's one-sided oscillation contradiction.
- Audits the algebraic cancellations inside `star_inequality` and `Data.primeRemainder_le`.

**Session 14 — Gelfond–Schnirelman mechanism and theta derivatives ([`Session14_Gelfond_Schnirelman_and_Theta_Derivatives.ipynb`](Session14_Gelfond_Schnirelman_and_Theta_Derivatives.ipynb))**

Reconstructs Layer 2 (`New/Derivatives/` and `New/UpperBound/Divisibility/`) in Python:
- Evaluates classical Gelfond–Schnirelman and Pritsker (`2005`) Chebyshev polynomial integrals in exact `Fraction` arithmetic (degrees 50 and 72) and isolates the product-formula cofactor barrier (`log |V| ≤ N log v₀ + log ‖P‖_∞`).
- Computes CM curve $d = 7$ ($j = -3375$) formal-group congruences, $\zeta_8$ ($M = 8$) tight-frame $p$-adic valuations at inert primes $p \in \{3, 5, 13\}$ vs. split $p = 11$, and bivariate $(z_1, z_5)$ Schur-jet $3$-adic divisibility (`n₁ + n₅ = 24`) against `predictedDivisibility`.
- Audits finite-tower prime-sum cancellations (`q₀ = 48, d = 23, a = 49,152`), `IsExceptional` elementary-divisor losses, and the $\sqrt{x}$ scale balance at $\log_{10} x = 30{,}000$.

**Session 15 — Twisted lattices, seesaw identities, and determinants ([`Session15_Twisted_Lattices_Seesaw_and_Determinants.ipynb`](Session15_Twisted_Lattices_Seesaw_and_Determinants.ipynb))**

Reconstructs `New/Reduction/Lattices/`, `New/UpperBound/Seesaw/`, `New/Spanning/`, and Theorem C determinant bounds in Python:
- Tests `log_product_formula`, `HeightLe.nonneg_of_one`, and `TwistedLattice.covolume_add_index_nonneg` over $\mathbb{Q}(\sqrt{5})$ and $\mathbb{Q}(i)$.
- Compares Hadamard and Fischer determinant upper bounds with product-formula lower bounds, demonstrates how a violated prime-sum remainder bound induces a product-formula violation, and checks the `star_inequality` error-margin ratio at $\log_{10} x = 30{,}000$.
- Explicitly constructs $U(1, \mathbb{F}_4) \subset U(2, \mathbb{F}_4)$ 1-step and 2-step chain seesaw identities (`c_ss = 6.0`), together with a finite Weyl–Heisenberg Theorem B Poincaré second-moment spanning experiment (`d₀ = 23, |t| = 6`).

**Session 16 — Behrend sparse sets and Selmer congruences ([`Session16_Behrend_Sparse_Sets_and_Selmer_Congruences.ipynb`](Session16_Behrend_Sparse_Sets_and_Selmer_Congruences.ipynb))**

Reconstructs host construction (`New/Reduction/Data/Existence.lean`) and Theorem C congruence/twisting machinery (`New/Congruences/` and `New/OneLift/`) in Python:
- Builds Behrend digit-sphere `Parameters.IsSparse` subsets (`q₀ = 18,480, d = 9,239, s = 66, l₀ = 2,187, #Φ_b = 648`), confirming zero 3-term progressions and zero forbidden relations vs. an arithmetic-progression baseline, and checks the asymptotic Behrend density bound (`IsLargeScale`).
- Simulates anticyclotomic character twists modulo $49$ shrinking Smith-normal-form Selmer lengths, verifies the first-order $\mathrm{GL}_2(\mathbb{F}_{11})$ Ribet identity modulo $5$, checks exact `Fraction` `ClearsProjection` & `denominatorBudget` bounds, and verifies $\mathbb{Q}(i)$ Hecke $L$-value ratios `CriticalPair.ratio` across an order-5 `MFoldTwist` satisfying `HasSmallRatios`.

**Architecture, dependency, and audit reports (`docs/`)**

- **[`docs/Alpoege_58_Step_and_Module_Map.md`](docs/Alpoege_58_Step_and_Module_Map.md):** Maps all 306 `grh/src/New/*` modules (122,391 code lines) and 495 `grh/src/Lib/*` modules (177,492 code lines) to Rubinstein's 15-step outline (v1.5.15), Askianakis's 58-operation audit (`arXiv:2612.00887v1`), `grh/REFERENCES.md`, and classical infrastructure vs. novel recombination (including Theorem C before/after tools).
- **[`docs/Theorem_ABC_Dependency_Map.md`](docs/Theorem_ABC_Dependency_Map.md):** Traces exact Lean 4 signatures, core structures (`Parameters`, `Data P`, `HeightLe`, `TwistedLattice`, `IsChainDatum`, `IsAuxiliaryForm`), and proof dependency DAGs for **Theorem A**, **Theorem B**, **Theorem C**, `star_inequality`, and `New.grh`.
- **[`docs/Sessions_01_to_12_Audit_Report.md`](docs/Sessions_01_to_12_Audit_Report.md):** Static JSON/AST, Colab badge (`11/12` legacy URLs fixed), dependency-pinning, missing CSV/JSON artifact, execution-state (`4` critical issues documented), and implementation-independence audit of `Session1.ipynb`–`Session12_Height_10000_Verification.ipynb`.

---

## Technologies and mathematical methods

| Technology / method | Purpose |
|---|---|
| Python | Research implementation and automation |
| Google Colab | Interactive computational environment |
| python-flint / FLINT | Arbitrary-precision numerical computation and zero isolation |
| Arb ball arithmetic | Rigorous numerical enclosures |
| Hardy Z-function | Real-valued checks for zeros on the critical line |
| Turing's method | Counting zeros up to a given height |
| Argument principle | Contour-based zero counting |
| mpmath | Selected numerical cross-checks |
| NumPy / Python standard library (`fractions`, `math`) | Exact rational arithmetic, linear algebra, and finite-group simulations in Sessions 13–16 |
| Lean 4 / `lsernau/grh-lean` reference analysis | Cross-checking proof architecture, theorem signatures, and formal module dependencies |

---

## Understanding the verification

The project combines several computational techniques:

1. **Zero counting:** Turing's method is used through FLINT to determine the number of zeros up to a given height.
2. **Zero isolation:** FLINT generates rigorous enclosures for individual zeros.
3. **Hardy Z-function checks:** Opposite signs at the endpoints of an interval establish the existence of a zero on the critical line within that interval.
4. **Precision comparison:** Results are compared at different working precisions to test numerical consistency.
5. **Reproducibility:** Exported data is reloaded and checked to ensure the recorded results remain consistent.

These techniques provide strong computational evidence within the tested finite region. The reliability of the conclusions also depends on the correctness of the underlying library implementations and the verification procedures.

In particular, using multiple functions from the same FLINT library should not be mistaken for fully independent verification by separate implementations.

---

## Current research direction

The research is now moving beyond simply increasing the number of verified zeros.

A recently announced formal proof claim by **Levent Alpöge, developed with assistance from Claude and formalized in Lean**, has introduced a new direction for investigation.

The next stage is to study:

- The mathematical structure of the claimed proof.
- The role of Lean theorem proving and formal verification.
- The main inequalities and intermediate theorems.
- The relationship between the formal proof and the classical theory of the zeta and Dirichlet L-functions.
- Whether individual components can be independently understood and reconstructed.

The objective is to understand the mathematics behind the claim rather than simply rely on the fact that a formal proof compiles.

This is an ongoing investigation. Formal verification, independent mathematical understanding, and wider peer review are distinct parts of the process.

---

## Important distinction

The results in this repository should be interpreted as **finite computational verification**, not as a proof of the Riemann Hypothesis.

Verifying zeros up to a finite height cannot establish that every non-trivial zero, at every possible height, lies on the critical line.

The project aims to maintain transparent calculations, reproducible results, and mathematically responsible conclusions.

---

## Author

Mohammed Owais
mohammedowaisshaik@gmail.com

Contributions, mathematical discussions, and constructive feedback are welcome.

---

*An ongoing computational exploration of one of mathematics' most important unsolved problems.*
