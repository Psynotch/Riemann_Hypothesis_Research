# Study Guide: Architecture of the Alpöge–Claude Lean Proof of RH & GRH

This guide documents the mathematical structure, formal verification trust boundary, and core inequalities of **Levent Alpöge's AI-assisted Lean 4 proof of the Riemann Hypothesis (RH) and Generalized Riemann Hypothesis (GRH)** for Dirichlet $L$-functions, focusing on the streamlined Lean 4 formalization in [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean).

It follows the five research questions set out in [`readme.md`](readme.md):
1. Mathematical structure of the claimed proof
2. Role of Lean theorem proving and formal verification
3. Main inequalities and intermediate theorems
4. Relationship to classical $\zeta(s)$ and Dirichlet $L(s, \chi)$ theory
5. How individual components can be independently understood and reconstructed

---

## 1. Primary Artifacts & Verification Context

| Artifact / Reference | Role | Key Facts |
|---|---|---|
| Original release (`alpo.ge/remark.pdf`, Nov 20, 2026) | Initial Lean formalization by Levent Alpöge with Claude | ~17M lines across 175,000+ files; community mirrors include `tamnd/riemann-lean` |
| [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) (`grh/` and `grh-compact/`) | Streamlined rewrites by Luke Sernau, Anthropic colleagues, and Claude | `grh/` ~300,000 lines (477k total with comments/blanks); `grh-compact/` ~76,000 lines; pinned to **Lean v4.35.0** and **Mathlib `56a00585`** |
| Lean FRO & Mathlib statement (Nov 21, 2026) + independent checkers | Kernel verification | Verified against Mathlib's `RiemannHypothesis` and checked by `leanchecker`, `nanoda`, `con-leche`, `con-ron`, and `Comparator` |
| Askianakis (`arXiv:2612.00887`, Dec 1, 2026) | Structural audit of the proof | Decomposes the argument into **58 logical steps**, tracing each to prior literature and identifying where existing methods were recombined |
| Rubinstein study outlines (Univ. of Waterloo) | Human-readable exposition | Groups the argument into Steps 1–4 (reduction), Steps 5–10 (theta lifts, covolume, main inequality), Steps 11–14 (Theorems A, B, C), and Step 15 (GRH extension) |

> **Important engineering note:** Building `grh/` or `grh-compact/` locally from source requires Lean `v4.35.0`, Mathlib `56a00585`, ~24 GB RAM (64 GB for `Comparator`), and 1–2 hours on 12 cores (`lake exe cache get`, `lake build`, `lake env lean scripts/PrintAxioms.lean`). Thus, local mathematical study is best done by reading the modular structure (`grh/GUIDE.md`, `grh/src/Statements.lean`, `grh/src/New/...`) and reconstructing the quantitative layers independently in Python.

---

## 2. The Trust Boundary in Lean 4

In `lsernau/grh-lean`, you do **not** have to read 300,000 lines to check what was proved. The trust boundary is isolated to three things:

1. **The Statement Specifications (`grh/src/Statements.lean`)** — imports only `Mathlib` and fixes the types of the target propositions:
   - `RiemannHypothesis` (Mathlib's built-in definition)
   - `RiemannZetaZerosOnLine`: $\zeta(s) = 0 \land s \notin \{-2, -4, \dots\} \land s \neq 1 \implies \operatorname{Re}(s) = 1/2$
   - `DirichletLNonvanishingRightOfHalf`: $\operatorname{Re}(s) > 1/2 \land (\chi \neq 1 \lor s \neq 1) \implies L(s, \chi) \neq 0$
   - `DirichletLZerosOnLine`: $0 < \operatorname{Re}(s) < 1 \land L(s, \chi) = 0 \implies \operatorname{Re}(s) = 1/2$
   - `PrimitiveDirichletLZerosOnLine`: special case for primitive characters $\chi$

2. **The Entry Point (`grh/src/Main.lean` + `grh/src/New/Main.lean`)** — derives all five theorems from a single half-plane theorem `New.grh : DirichletLNonvanishingRightOfHalf`:
   - `New.zeros_on_line`: uses the functional equation symmetry $s \mapsto 1 - s$ (and non-vanishing of `χ.gammaFactor s` for $\operatorname{Re}(s) > 0$) so that a zero $s$ with $0 < \operatorname{Re}(s) < 1$ would place either $s$ or $1 - s$ in $\operatorname{Re} > 1/2$, unless $\operatorname{Re}(s) = 1/2$.
   - `New.zeta_zeros_on_line`: treats $\zeta(s)$ as the $L$-function of the trivial character modulo $1$, using symmetry of `completedRiemannZeta` and excluding poles of `Gammaℝ` at $0, -2, -4, \dots$.

3. **Axiom Check (`#print axioms`)** — all five theorems depend solely on Lean's three standard foundational axioms:
   - `propext`
   - `Classical.choice`
   - `Quot.sound`

All internal definitions (`Data`, `Space`, `Theta`, `Selmer`, `Lib/Speed` instance priorities, etc.) sit inside the proof and cannot alter the mathematical meaning of the five exported theorem statements.

---

## 3. Top-Down Proof Pipeline

Reading backwards from `New.grh` reveals four clean conceptual layers:

```
[Theorems A, B, C]  (Upper bound on short forms + Spanning second moment + Lower bound via twisted determinants)
        │
        ▼
[star_inequality]   (New/Reduction/MainInequality.lean):  m · totalRemainder ≤ f · a · (log b)⁵
        │
        ▼
[One-sided bound]   (New/Reduction/OneSidedBound.lean):   R_{q₀}(y) ≤ y^(-1/2 + ε) eventually
        │
        ▼
[Landau criterion]  (New/Reduction/Zeros/Criterion.lean): L(s, ψ) ≠ 0 for Re(s) > 1/2  ──►  RH & GRH
```

### Layer 1: From a One-Sided Inert-Prime Bound to Zero-Free Half-Planes

**Files:** `New/Reduction/Zeros/PrimeError.lean`, `New/Reduction/Zeros/Criterion.lean`, `Lib/Analytic/Landau.lean`, `Lib/Analytic/QuadraticTwist.lean`

Given any Dirichlet modulus $q \ge 1$, the proof passes to an augmented modulus $q_0 = 18480\,q$ (note $18480 = 16 \cdot 3 \cdot 5 \cdot 7 \cdot 11$) and selects an auxiliary prime $d \equiv q_0 / 2 - 1 \pmod{q_0}$.

Because $q_0 \mid 2(d + 1)$ and $16 \mid q_0$:
- $d \equiv 7 \pmod 8$, so $\chi_K(2) = (2/d) = +1$ (the prime $2$ splits in $K = \mathbb{Q}(\sqrt{-d})$).
- For every odd prime $p \mid q_0$, $d \equiv -1 \pmod p$, and since $d \equiv 3 \pmod 4$, quadratic reciprocity gives $\chi_K(p) = (-d/p) = (p/d) = (1/p) = +1$.
- Hence **every prime dividing $q_0$ splits in $K = \mathbb{Q}(\sqrt{-d})$**.

Define the **inert-prime residue weight** (for $n \equiv 1 \pmod{q_0}$, and $0$ otherwise):
$$\lambda_{d, q_0}(n) = \Lambda(n)\bigl(1 - \chi_K(n)\bigr)$$
Since $\chi_K(n) \in \{-1, 0, 1\}$, we have $0 \le \lambda_{d, q_0}(n) \le 2\Lambda(n)$: split primes drop out ($1 - 1 = 0$), and inert primes receive double weight ($1 - (-1) = 2$).

Define the smoothed remainder:
$$R_{q_0}(x) = \sum_{\substack{1 \le n \le x \\ n \equiv 1 \pmod{q_0}}} \lambda_{d, q_0}(n)\left(\frac{1}{n} - \frac{1}{x}\right) - \frac{\log x}{\varphi(q_0)} - c_{q_0}$$
where $c_{q_0} = \operatorname{Re} G_{q_0}(1)$ and
$$\varphi(q_0)\, G_{q_0}(s) = \sum_{\psi \bmod q_0} \left(\frac{L_{\text{entire}}'(s, \psi \chi_K)}{L_{\text{entire}}(s, \psi \chi_K)} - \frac{L_{\text{entire}}'(s, \psi)}{L_{\text{entire}}(s, \psi)}\right) - 1.$$

For $\operatorname{Re}(s) > 1$, partial summation gives the Laplace transform of $v \mapsto R_{q_0}(e^v)$:
$$\int_0^\infty R_{q_0}(e^v)\, e^{(1-s)v}\, dv = \frac{G_{q_0}(s) - s\,G_{q_0}(1)}{s(s - 1)},$$
whose pole residue at any $s \neq 1$ is
$$r(s) = \frac{n(s) - n'(s)}{\varphi(q_0)\,s(1 - s)},$$
where $n(s)$ counts zero multiplicities of $L_{\text{entire}}(\cdot, \psi)$ and $n'(s)$ counts zero multiplicities of the quadratic twists $L_{\text{entire}}(\cdot, \psi\chi_K)$.

**Why this avoids circularity (no assumption about real zeros):**
1. Fix a target zero $\rho \neq 1$ with $\operatorname{Re}(\rho) > \beta > 1/2$.
2. Using a quadratic-twist zero-density estimate (`exists_entireL_quadTwist_ne_zero`, derived from Pólya–Vinogradov), choose a prime $d \equiv d_0 \pmod{q_0}$ such that **no** twisted $L$-function $L_{\text{entire}}(s, \chi\chi_K)$ vanishes inside the finite box $\operatorname{Re}(s) \ge \beta,\ |\operatorname{Im}(s)| \le |\operatorname{Im}(\rho)|$.
3. Inside that box, $n'(s) \equiv 0$, so $r(s) = \frac{n(s)}{\varphi(q_0)\,s(1-s)}$ is **purely nonnegative** along the real segment $(\beta, 1)$ (and $0$ on $[1, \infty)$).
4. Applying **Landau's oscillation lemma** (`IsPolar.landau`): a **one-sided** bound $R_{q_0}(x) \le x^{\beta - 1}$ for all large $x$ rules out any poles of $r(s)$ in $\operatorname{Re}(s) > \beta$, forcing $n(\rho) = 0$ and thus $L(\rho, \psi) \neq 0$.

---

### Layer 2: The Main Inequality (`star_inequality`) and Theorems A, B, C

**Files:** `New/Reduction/MainInequality.lean`, `New/Reduction/OneSidedBound.lean`, `New/Reduction/PrimeSums.lean`, `New/Reduction/ShortAndEnough.lean`, `New/Determinant/Twist/LongForms.lean`

To prove $R_{q_0}(x) \le C x^{-1/2 + 6\varepsilon}$, the proof sets up a twisted lattice `D.targetLattice` of good algebraic automorphic forms `D.targetForms` on an indefinite unitary group $U(Y_0)$ of rank $r$, lifted via a chain of $m \in [\sqrt{x}, 2\sqrt{x}]$ theta lifts (`D.Θ`) to $U(Y_m)$, and twists indexed by $m$-fold anticyclotomic characters $\vartheta$.

Writing `dim = D.targetDim`, `loss = f · a · log⁴ b`, and `indexPerDim = 10 log(1 + 2b²) · f a log³ b`, three major theorems produce a double-sided sandwich for a family of $n$ linearly independent target forms:

- **Theorem A — Short Forms** (`span_short_integralRamified_eq_top`, `indexLe_normalizedPoincare` in `ShortAndEnough.lean`):
  Ramified source forms on definite $U(X_0)$ span the source space via integral forms whose normalized Poincaré images have short theta lifts:
  $$\| \Theta_1(\text{normalizedPoincare } g\, \varphi) \|_\sigma^2 \le \exp\bigl(\text{mainAmount} - m\cdot \text{totalRemainder} + \text{loss}\bigr)$$
  and bounded denominator index $\delta \le \text{dim}\cdot \text{indexPerDim}$.
  - *Mechanism:* Composite theta lifts satisfy a seesaw identity (`D.seesaw_identity`) turning them into chains on definite spaces $X_0 \to \dots \to X_m$ restricted to $Y_m$; Taylor coefficients ("jets" $P(\partial)F(0)$) acquire guaranteed $p$-adic divisibility (`gain`) at inert primes from formal-group/vacuum derivatives (`New/Derivatives`), while archimedean norm bounds (`s_∞`) charge each derivative order $j$ by $\log j! + j \log(M / \Omega)$.

- **Theorem B — Enough Forms** (`enough_forms` in `ShortAndEnough.lean`):
  A small set $t$ of translates $g \in \text{chosenGL}$ satisfies $\#t \cdot \dim(\text{ramifiedSourceForms}) \le 5\,\text{dim}\,\log(1 + 2b^2)$ while spanning almost all of `targetForms`:
  $$n \ge \left(1 - \frac{4}{b^2}\right)\text{dim} \ge \frac{1}{2}\text{dim}.$$
  - *Mechanism:* A Petersson-type second moment (`New/Spanning`) using truncated Bessel functions ("cuts") and unfolding shows that Poincaré series spread nearly uniformly across the target eigenspaces.

- **Theorem C — Integral Forms Are Long** (`integral_forms_long` in `LongForms.lean`):
  For any family of $n \ge (1 - 4/b^2)\text{dim}$ linearly independent target forms with index $\delta$ and covolume $V$:
  $$\text{dim} \cdot (\text{mainAmount} - 3\,\text{loss}) \le V + 2\delta.$$
  - *Mechanism:* Complete the $n$ forms to a basis using auxiliary forms (`IsAuxiliaryForm`), pick a family of **regular twists** $\xi_\iota$ (`FitTwistsExist` via congruences, Galois representations, and anticyclotomic Selmer bounds in `New/Congruences`), bound the height of the ratio of chain Gram determinants $Z(1) / Z(\xi_\iota)$ via the exchange identity (`New/Determinant`), Siegel–Weil / Rallis inner-product formulas (`New/OneLift`), and apply the product formula (`HeightLe.nonneg_of_one`).

**The Sandwich (`star_inequality`):**
Combining Theorem C (lower bound), Hadamard's inequality $V \le n(\text{mainAmount} - m\,\text{totalRemainder} + \text{loss})$, and $n \le \text{dim}$:
$$\text{dim} \cdot (\text{mainAmount} - 3\,\text{loss}) \le n(\text{mainAmount} - m\,\text{totalRemainder} + \text{loss}) + 2\delta$$
$$\implies \text{mainAmount cancels!} \quad n \cdot (m\cdot \text{totalRemainder}) \le \text{dim}\cdot (4\,\text{loss} + 2\,\text{indexPerDim}).$$
Dividing by $n \ge \text{dim}/2$ gives:
$$m \cdot \text{totalRemainder} \le f \cdot a \cdot (\log b)^5.$$
Dividing by $m \cdot a \cdot \#\Phi_b$ (with $f = \varphi(q_0)\#\Phi_a$ and $\#\Phi_a \le \#\Phi_b \log b$) and absorbing the Prime Number Theorem error at the much larger cut-off $x_1$ yields:
$$R_{q_0}(x) \le \frac{\varphi(q_0)\log^6 b}{m} + |R_{q_0}(x_1)| + \log b \cdot |R_1(x_1)| \le (64\varphi(q_0) + 3)\,x^{-1/2 + 6\varepsilon}.$$

---

## 4. Parameter & Scale Hierarchy (`New/Reduction/Data/Sizes.lean`)

The asymptotic scales satisfy $( \log b )^{100} \le x$, $x^{10^6} \le x_1$, $x_1^{10^6} \le b$, and $\log\log b \ge 10^{12} P.\text{constantBound}$ as $x \to \infty$ (for $0 < \varepsilon < 1/100$, taking $\log b \in [x^\varepsilon, x^\varepsilon + 1]$ and $x_1 = \lfloor \exp(x^{\varepsilon / 6}) \rfloor$):

| Parameter | Role in Proof | Asymptotic Size |
|---|---|---|
| $q_0, d$ | Base modulus ($18480 \mid q_0$) and CM prime $d \equiv q_0/2 - 1 \pmod{q_0}$ | Fixed wrt $x$ |
| $m$ | Number of iterated theta lifts (power of $2$) | $m \in [\sqrt{x}, 2\sqrt{x}]$ |
| $r, k, t$ | Target rank $r$ (power of $3$), source rank $k = r + 1 - m$, step $t = 5r$ | $r \in [x^5, 3x^5]$, $k \in [r/2, r]$ |
| $T, f$ | Number of $a$-places $T = q_1/q_0$ ($\equiv 1 \pmod{q_0}$), total infinite places $f = T\varphi(q_0)$ | $T \in [x^{11}, x^{11}(\log b)^{1/5}]$ |
| $\Phi_b$ | Sparse Behrend-type set of places $\equiv -1 \pmod{q_0}$ | $\#\Phi_b \ge T / \log b$ |
| $a$ | Derivative order at $a$-places; prime sum cutoff | $a = x \cdot b$ |
| $M = p_0 p_1$ | Product of two primes $\equiv 1 \pmod{q_2^2}$ | $M \in [b^{20}, b^{22}]$ |
| $N$ | Auxiliary level prime $\equiv 1 \pmod{q_2^2}$ | $\log N \in [m\log b, 30 m\log b]$ |
| $\text{errorUnit}$ | Fundamental error scale | $f \cdot a \cdot \log^3 b$ |

Because $m \asymp \sqrt{x}$ while $\log b \le 2x^\varepsilon$, the main ratio $\frac{\log^6 b}{m}$ decays like $x^{-1/2 + 6\varepsilon}$, beating the square-root barrier needed by Landau's criterion.

---

## 5. Classical Foundations (`src/Lib`) vs. Novel Recombination (`src/New`)

A key finding of Askianakis (`arXiv:2612.00887`) and Sernau's division between `src/Lib` (495 files) and `src/New` (306 files) is how classical machinery is recombined:

| Folder | Role | Classical Counterparts & Sources |
|---|---|---|
| `src/Lib` | Background theories missing from Mathlib | Landau's lemma (`Montgomery–Vaughan`), Pólya–Vinogradov twist zero density, Prime Number Theorem in progressions, Class Field Theory (`artin_reciprocity`), Shimura varieties, $\ell$-adic & $p$-adic Hodge theory (`Kisin modules`), Chowla–Selberg, Siegel–Weil & Rallis formulas, Arthur/simple trace formula |
| `src/New/Reduction` | Analytic reduction & bookkeeping | Pritsker / Gelfond–Schnirelman prime sums; Granville–Stark; Bombieri–Stepanov / van Frankenhuijsen style size vs. divisibility balance |
| `src/New/Derivatives` | Prime-counting Taylor derivatives | Formal-group logarithmic derivatives on theta functions generating $p$-adic divisibility at inert primes |
| `src/New/UpperBound` | Composite lift & seesaw | Iterated seesaw identities between definite unitary groups $U(X_j)$ and $U(Y_j)$ |
| `src/New/Spanning` | Target coverage | Petersson-type second moment over truncated Bessel cuts |
| `src/New/Determinant`, `OneLift`, `Congruences` | Lower bound on covolume | Exchange identities across a two-grid path of $m^2$ turns; Hecke $L$-values via Rallis formula; anticyclotomic Selmer-group bounds & level-raising congruences to control denominators |

---

## 6. Independent Reconstruction Plan (Sessions 13+)

Rather than merely trusting that `grh-lean` compiles, our ongoing sessions reconstruct and numerically test each accessible mathematical pillar in Python:

- **Session 13 (`Session13_One_Sided_Criterion_and_Prime_Sum_Reconstruction.ipynb`):**
  Reconstructs Layer 1 and the `star_inequality` accounting:
  1. Verifies the splitting law $p \mid q_0 \implies \chi_K(p) = +1$ and the asymptotic scale inequalities in `Sizes.lean`.
  2. Computes exact $\lambda_{d, q}(n)$, $L(1, \chi)$, $L'(1, \chi)$, $c_q = \operatorname{Re} G_q(1)$, and $R_q(x)$ up to $x = 5 \times 10^5$ for $q \in \{1, 8\}$ and $d \in \{7, 23, 31\}$.
  3. Numerically checks the Laplace transform identity $\int_0^\infty R_q(e^v) e^{(1-s)v}\,dv = \frac{G_q(s) - s\,G_q(1)}{s(s-1)}$ and simulates Landau's oscillation mechanism for a hypothetical off-line zero.
  4. Audits the exact cancellations inside `star_inequality` and `Data.primeRemainder_le`.
- **Planned Follow-up Sessions:**
  - **Session 14:** Gelfond–Schnirelman / Pritsker polynomial method toy model (explaining *why* size vs. divisibility bounds sums of $\Lambda(n)$ without theta lifts).
  - **Session 15:** Toy model of the Siegel–Weil / seesaw / Gram-determinant height argument on low-rank definite unitary lattices.
  - **Session 16:** Deeper dive into `New/Derivatives` and `New/Congruences` (Selmer-group denominator clearing & Behrend sparse sets).
