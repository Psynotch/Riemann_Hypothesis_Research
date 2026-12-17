# Theorems A, B, and C: Exact Lean Signatures, Data Structures, and Dependency Map

This document traces the exact Lean 4 signatures, hypotheses, core structures, and module/theorem dependencies from the top-level RH/GRH statements in [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) (`grh/src/`) down through `New.star_inequality` (`New/Reduction/MainInequality.lean`) into **Theorem A**, **Theorem B**, and **Theorem C**.

---

## 1. End-to-End Dependency Flow (From GRH/RH Down to Theorems A, B, C)

```mermaid
flowchart TD
    ST["Statements.lean & Main.lean<br/>riemannHypothesis, LFunction_ne_zero_of_half_lt_re,<br/>LFunction_eq_zero_re, LFunction_eq_zero_re_of_isPrimitive"]
    NM["New/Main.lean<br/>zeros_on_line, zeta_zeros_on_line"]
    GRH["New/Reduction/OneSidedBound.lean<br/>New.grh : DirichletLNonvanishingRightOfHalf"]
    CRIT["New/Reduction/Zeros/Criterion.lean<br/>LFunction_ne_zero_of_primeRemainder_le"]
    OSB["New/Reduction/OneSidedBound.lean<br/>eventually_primeRemainder_le_rpow<br/>Data.primeRemainder_le"]
    QUAD["Lib/Analytic/QuadraticTwist.lean & Landau.lean<br/>exists_entireL_quadTwist_ne_zero, IsPolar.landau"]
    PNT["New/Reduction/Zeros/PrimeNumberTheorem.lean<br/>eventually_abs_primeRemainder_le"]
    STAR["New/Reduction/MainInequality.lean<br/>star_inequality: D.m * D.totalRemainder <= D.f * D.a * D.logB^5"]
    THMA["Theorem A (ShortAndEnough.lean)<br/>span_short_integralRamified_eq_top<br/>indexLe_normalizedPoincare"]
    THMB["Theorem B (ShortAndEnough.lean)<br/>enough_forms"]
    THMC["Theorem C (LongForms.lean)<br/>integral_forms_long"]

    ST --> NM --> GRH
    ST --> GRH
    GRH --> CRIT
    GRH --> OSB
    CRIT --> QUAD
    OSB --> PNT
    OSB --> STAR
    STAR --> THMA
    STAR --> THMB
    STAR --> THMC
```

### 1.1 Exact Top-Level Reduction Signatures

* **`grh/src/Statements.lean`** (L1–16) & **`grh/src/Main.lean`** (L5–22):
  ```lean
  def RiemannZetaZerosOnLine : Prop :=
    ∀ s : ℂ, riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * ((n : ℂ) + 1)) → s ≠ 1 → s.re = 1 / 2
  def DirichletLNonvanishingRightOfHalf : Prop :=
    ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
      1 / 2 < s.re → (χ ≠ 1 ∨ s ≠ 1) → DirichletCharacter.LFunction χ s ≠ 0
  def DirichletLZerosOnLine : Prop :=
    ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
      0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2
  def PrimitiveDirichletLZerosOnLine : Prop :=
    ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N),
      χ.IsPrimitive → ∀ s : ℂ, 0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2

  theorem riemannHypothesis : RiemannHypothesis := New.zeta_zeros_on_line New.grh
  theorem LFunction_ne_zero_of_half_lt_re : DirichletLNonvanishingRightOfHalf := New.grh
  theorem LFunction_eq_zero_re : DirichletLZerosOnLine := New.zeros_on_line New.grh
  ```
* **`New/Reduction/OneSidedBound.lean`**:
  * `theorem grh : DirichletLNonvanishingRightOfHalf` (L239) — induces `χ` modulo `q₀ = 18480 * q`, takes `d₀ = 9240 * q - 1`, feeds `eventually_primeRemainder_le_rpow` to `New.LFunction_ne_zero_of_primeRemainder_le` (`Criterion.lean` L37).
  * `theorem eventually_primeRemainder_le_rpow {q₀ : ℕ} [NeZero q₀] (hq₀ : 18480 ∣ q₀) {d : ℕ} [hd_prime : Fact d.Prime] (hd : d ≡ q₀ / 2 - 1 [MOD q₀]) {ε : ℝ} (hε : 0 < ε) : ∀ᶠ y : ℝ in atTop, primeRemainder d q₀ y ≤ y ^ (-1 / 2 + ε)` (L200–202).
  * Uses `Data.primeRemainder_le` (L33), which divides `star_inequality` by `D.m * D.a * #D.bPlaces` and bounds the two `x₁` remainders via `PrimeNumberTheorem.eventually_abs_primeRemainder_le`.
* **`New/Reduction/MainInequality.lean`**:
  ```lean
  theorem star_inequality {P : Parameters} (D : Data P) :
      D.m * D.totalRemainder ≤ D.f * D.a * D.logB ^ 5
  ```
  (L87–88) — combines Theorem B (`enough_forms`), Theorem A (`span_short_integralRamified_eq_top` + `indexLe_normalizedPoincare`), Hadamard's bound (`TwistedLattice.covolumeLe_of_normSqAt_le`), and Theorem C (`integral_forms_long`) so `D.targetDim * D.mainAmount` cancels between the upper and lower sides.

---

## 2. Core Data Structures and Parameter Calibration

### 2.1 `New.Parameters` (`New/Reduction/Data/FieldsAndPlaces.lean` L64–74)

```lean
structure New.Parameters where
  q₀ : ℕ
  d : ℕ
  dvd_q₀ : 18480 ∣ q₀
  d_prime : d.Prime
  q₀_dvd_and_not_dvd : q₀ ∣ 2 * (d + 1) ∧ ¬q₀ ∣ d + 1
```

* **`q₀` and `d`:** Since $16 \mid 18480 \mid q_0$, the congruence $q_0 \mid 2(d+1) \land \neg(q_0 \mid d+1)$ gives $d \equiv q_0/2 - 1 \pmod{q_0}$ and $d \equiv 7 \pmod{8}$, with every prime dividing $q_0$ satisfying $(p/d) = 1$ (`chiK_eq_one_of_dvd`).
* **Cyclotomic host field at exponent `s` (`FieldsAndPlaces.lean`):**
  * `New.l₀ s := 3 ^ (Nat.log 3 s + 4)` (least power of $3$ above $27s$).
  * `towerDeg s = 3 * l₀ s * 2 ^ s`, `q₁ s = q₀ * towerDeg s`, `q₂ s = (q₀ * d) ^ (s + 6)`.
  * `P.E s` $= K(\zeta_{q_1})$ for $K = \mathbb{Q}(\sqrt{-d})$; its infinite places `P.Φ s` identify with `Gal(E/K) ≃* (ZMod q₁)ˣ`.
  * `P.bigOmega s = exp(γ - Re L'/L(1, χ_K)) * 2π / rd_E`.

### 2.2 `New.Data P` (`New/Reduction/Data/AdmissibleData.lean` L58–265; `PrimeSums.lean` L59–74)

* **Additional `Parameters` predicates/bounds (`AdmissibleData.lean` L58, L67):**
  * `Parameters.IsSparse (P : Parameters) (s L : ℕ) (T : Finset (P.Φ s)) : Prop` (L58): forbids places $\sigma, \tau, \rho \in T$ with $\tau/\sigma \equiv \pm \ell^i$ and $\rho/\sigma \equiv \pm \ell^j$ modulo the prime-to-$\ell$ part of $q_1$ for primes $\ell \le L$ and $0 < i < j < l_0(s)$.
  * `Parameters.logLevelMin s m κ M logB = log N₋` (L67) where $N_- = \bar{\kappa}^m (M\,\mathrm{rd}_E / 2\pi)^{m-1} b^{-15/2}$.

```lean
structure New.Data (P : Parameters) where
  natX natX₁ natB : ℕ
  logX logX₁ logB : ℝ
  exp_logX : exp logX = natX
  exp_logX₁ : exp logX₁ = natX₁
  exp_logB : exp logB = natB
  constantBound_le : 1e12 * P.constantBound ≤ log logB
  mul_log_logB_le_logX : 100 * log logB ≤ logX
  logX_le_logX₁ : 1e6 * logX ≤ logX₁
  logX₁_le_logB : 1e6 * logX₁ ≤ logB
  log_logX₁_le_log_logB : 6 * log logX₁ ≤ log logB
  m r towerExp : ℕ
  m_mem : (m : ℝ) ∈ Icc (exp (logX / 2)) (2 * exp (logX / 2))
  r_mem : (r : ℝ) ∈ Icc (exp (5 * logX)) (3 * exp (5 * logX))
  exists_m_eq_two_pow : ∃ e : ℕ, m = 2 ^ (e + 1) ∧ towerExp = (e + 1) * 22
  exists_r_eq_three_pow : ∃ e : ℕ, r = 3 ^ (e + 1)
  towerExp_le : towerExp ≤ 32 * logX
  dvd_natB : P.q₁ towerExp * natX₁ ∣ natB
  bPlaces : Finset (P.Φ towerExp)
  placeClass_of_mem_bPlaces : ∀ σ ∈ bPlaces,
    P.placeClass (P.q₀.dvd_mul_right (towerDeg towerExp)) σ = -1
  towerDeg_le_card_bPlaces_mul : towerDeg towerExp ≤ bPlaces.card * logB
  sparse : P.IsSparse towerExp ((r + 1 - m) * (5 * r)) bPlaces
  weight : P.Φ towerExp → ℕ
  weight_eq (τ : P.Φ towerExp) : weight τ = if τ ∈ bPlaces then natB else natX * natB / natX₁
  levelPrime : Fin 2 → ℕ
  levelPrime_prime (i : Fin 2) : (levelPrime i).Prime
  levelPrime_modEq_one_q₂_sq (i : Fin 2) : levelPrime i ≡ 1 [MOD P.q₂ towerExp ^ 2]
  levelPrime_injective : levelPrime.Injective
  levelPrime_mem (i : Fin 2) : (levelPrime i : ℝ) ∈ Icc (exp logB ^ 10) (exp logB ^ 11)
  piMBar : 𝓞 P.K
  piMBar_mul_star : piMBar * star piMBar = levelPrime 0 * levelPrime 1
  N : ℕ
  N_prime : N.Prime
  N_modEq_one_q₂_sq : N ≡ 1 [MOD P.q₂ towerExp ^ 2]
  log_N_mem : log N ∈ Icc (P.logLevelMin towerExp m weight (levelPrime 0 * levelPrime 1) logB)
    (P.logLevelMin towerExp m weight (levelPrime 0 * levelPrime 1) logB + √logB)
  piN : 𝓞 (P.E towerExp)
  piN_mul_star : piN * star piN = N
```

**Existence:** Proven at all large integers $x$ by `New.eventually_exists_data` (`New/Reduction/Data/Existence.lean` L898), using Behrend's sphere encoding `exists_three_term_free` for `bPlaces` and Siegel–Walfisz short prime intervals for `levelPrime 0`, `levelPrime 1`, and `N`.

**Key Derived Fields on `D : Data P`:**
* **Ranks & Gaps:** `D.k := D.r + 1 - D.m` (source rank), `D.t := 5 * D.r` (rank increment), `D.n j := D.k + j * (D.t + 1)` (chain space $X_j$ ranks), `D.halfGap := D.r ^ 8`, `D.gap := 2 * D.halfGap`, `D.posRank j := D.k + j - 1`.
* **Scales & Levels:** `D.a := D.natX * D.natB`, `D.offWeight := D.a / D.natX₁`, `D.M := D.levelPrime 0 * D.levelPrime 1`, `D.errorUnit := D.f * D.a * D.logB ^ 3`.
* **Places & Weights:** `D.aPlaces := {τ | P.placeClass _ τ = 1}` (`#D.aPlaces = towerDeg D.towerExp`, `D.f = #D.aPlaces * P.q₀.totient`), `D.shiftedWeight i σ := D.weight σ + (i + 1) * D.halfGap`, `D.liftWeight j σ := D.shiftedWeight (2 * j) σ`.
* **Prime Sums & Main Term (`PrimeSums.lean`):**
  * `D.primeSum y σ := ∑ ν ∈ Icc 1 D.a, lambdaKResidueClass P.d 1 ν * (y / ν - D.weight (D.placeOfInt (-ν) * σ))⁺`
  * `D.jetSize j := log j! + j * log (D.M / P.bigOmega D.towerExp)`
  * `D.directionAmount := ∑ σ : D.Φ, (D.jetSize (D.weight σ) - D.primeSum (D.weight σ) σ)`
  * `D.mainAmount := D.m * D.k * D.directionAmount` (verified `0 ≤ D.mainAmount`, L295)
  * `D.mainPrimeSum := D.a * (log D.a - (∑ τ, log (D.weight τ)) / D.f + (logDerivMean P.d 1 1).re)`
  * `D.totalRemainder := ∑ τ ∈ D.aPlaces, (D.primeSum D.a τ - D.mainPrimeSum)`
* **Twists (`LevelAndTwists.lean`):**
  * `TameChar`: bundles `toAutChar : AutChar D.E`, `Q : Finset (FinPlace D.E)`, `tamePart`, `hasWeight` (weight `0`), `tamePart_eq_one` outside `Q`, `star_notMem` ($Q \cap \bar{Q} = \emptyset$), and `coprime : (D.M * D.N).Coprime (∏ w ∈ Q, w.q)`.
  * `Twist`: extends `TameChar` requiring `tamePart_ne_one` on $Q$.
  * `MFoldTwist` (L372–374): extends `D.Twist` with `pow_ne_one : ∀ n ∈ D.LiftIndex, ∀ w ∈ Q, tamePart w ^ n ≠ 1`, where `LiftIndex := Icc 1 D.m`.

### 2.3 `New.HeightLe` (`New/Reduction/Lattices/Heights.lean` L30–48, L191)

```lean
structure PrimePadicIso : Type where
  prime : Nat.Primes
  iso : ℂ ≃+* PadicAlgCl prime

def HeightLe (c : ℝ) (y : PrimePadicIso → ℂ) : Prop :=
  ∃ (H : ℂ) (α : ℝ) (h : ℕ → ℝ), H ≠ 0 ∧ (∀ l : ℕ, 0 ≤ h l) ∧
    (∀ σ : ℂ ≃+* ℂ, ‖σ H‖ ≤ exp α) ∧
    (∀ ι : PrimePadicIso, ‖ι.iso (H * y ι)‖ ≤ ((ι.prime : ℕ) : ℝ) ^ h ι.prime) ∧
    ∀ T : Finset ℕ, (∀ l ∈ T, l.Prime) → α + ∑ l ∈ T, h l * log l ≤ c
```
* Notice that the multiplier $H \neq 0$ and its archimedean bound $\alpha$ are **uniform over $\iota$**, while $y(\iota)$ can vary with $\iota = (\ell, \iota_\ell)$.
* **Product-formula key lemma:** `HeightLe.nonneg_of_one (h_one : HeightLe c 1) : 0 ≤ c` (L191) deduces $0 \le c$ via `log_product_formula` applied to $N_{\mathbb{Q}(H)/\mathbb{Q}}(H) \in \mathbb{Q}^\times$. Multiplicativity (`mul`, `prod`, `pow`) and monotonicity (`mono`, `rpow_mul`) form the calculus used throughout Theorem C.

### 2.4 `New.TwistedLattice` & `D.targetLattice` (`TwistedLattice.lean` L109–164, L275, L477; `IntegralTargetForms.lean` L64–83)

```lean
structure TwistedLattice (V T : Type) where
  Space : T → Type
  -- inner product spaces & norms
  lift : ∀ ξ : T, V →ₗ[ℂ] Space ξ
  IsAllowed : ℕ → T → Prop
  lattice : ∀ ξ : T, ∀ ι : PrimePadicIso, Submodule ι.integers (Space ξ)
  norm_inner_le_one : ...
  Coord : Type
  coord : Space 1 →ₗ[ℂ] Coord → ℂ
  gramMatrix : Matrix Coord Coord ℚ
  posDef_gramMatrix : ...
  inner_eq : ...
```
With:
* `IndexLe (y : S → V) (δ : ℝ)`: exists `e : ℕ → ℝ` (`0 ≤ e l`, `∑_{l ∈ T} e l * log l ≤ δ`) and for every `ι : PrimePadicIso` an `ι.integers`-matrix $u$ carrying $y$ into `L.integralVectors ι` with $|\det u|_\iota \ge \ell^{-e(\ell)}$.
* `CovolumeLe (y : S → V) (c : ℝ) := ∀ σ : ℂ ≃+* ℂ, ‖(formGram (L.gramMatrix.map (↑)) (L.conjCoord σ ∘ y)).det‖ ≤ exp c`.
* **Product formula for twisted lattices (`TwistedLattice.covolume_add_index_nonneg`, L477–488):** Given `h_inj` (injectivity of `lift ξ`), `h_indep`, `h_card`, `hθ : ∀ ι, IsAllowed ι.prime (θ ι)`, `hc : CovolumeLe y c`, `hδ : IndexLe y δ`, `hγ_ne`, `hz_int`, `hz_short`, `hγ` (`HeightLe` on `‖γ (θ ι)‖⁻²`), and `hZ` (`HeightLe` on `volume 1 / volume (θ ι)`), concludes:
  `0 ≤ c + 2 * δ + n' * (b_short + b_denom) + b_volume`.
* **`D.targetLattice : TwistedLattice D.targetForms D.MFoldTwist` (`IntegralTargetForms.lean` L64):**
  * `lift := D.Θ` (the lower chain of $m$ theta lifts to forms on $Y_m$)
  * `IsAllowed l ϑ := l.Coprime ϑ.normQ`
  * `lattice _ ι := integralForms ι.place`
  * `normSqAt_targetLattice`: `D.targetLattice.normSqAt y σ = (D.Θ 1 y).normSqAt σ`
  * `volume_targetLattice`: `D.targetLattice.volume ϑ = D.chainDeterminant ϑ`

### 2.5 `New.Data.IsChainDatum` & `compositeLift` (`New/UpperBound/Objects/Columns.lean` L914–994; `SeesawIdentity.lean` L612–660)

```lean
-- Columns.lean L960–964:
structure IsChainDatum (ϑ : D.Twist) (Ψ : D.Translations →₀ ℂ) : Prop extends
    IsAdmissibleCoeffs (D.admissibleTranslations ϑ.normQ ∩ D.supportedTranslations (D.M * ϑ.normQ))
      ϑ.normQ 1 (ϑ.Q = ∅) (D.M ^ (3 * D.f * D.m * D.n D.m ^ 2)) Ψ where
  isInvariant : (gluedTensor Ψ).IsInvariant ϑ

-- Columns.lean L992–994:
noncomputable def compositeLift (ϑ : D.TameChar) (Ψ : D.Translations →₀ ℂ) (φ : D.SourceForm) :
    AlgForm (E := D.E) (D.Y D.m) D.columnsY (D.lastEntry D.m) :=
  restrictToYOfEq D.m_eq_two_mul_varrho_add_two (chainOfTensor ϑ φ (gluedTensor Ψ))
```
* A chain datum $\Psi$ is a finitely supported linear combination of adelic matrix tuples `t : D.Translations` (one translation per step of the upper chain $X_0 \to \cdots \to X_m$), admissible at denominator `1` outside `ϑ.normQ`, supported on level-compatible translations, bounded by $M^{3 f m n_m^2}$ when $\vartheta.Q = \emptyset$ (in particular $\vartheta = 1$), and whose glued tensor `gluedTensor Ψ` is level-invariant at every $X_j$.
* `compositeLift ϑ Ψ φ := restrictToYOfEq ... (chainOfTensor ϑ φ (gluedTensor Ψ))` maps source forms $\varphi$ along the upper chain of $m$ lifts and restricts from $X_m$ to $Y_m$.

### 2.6 `New.Data.IsAuxiliaryForm` (`New/Determinant/Twist/LongForms.lean` L43–50)

```lean
structure IsAuxiliaryForm (γ : D.MFoldTwist → ℂ) (y : D.targetForms) : Prop where
  smul_lift_mem_integralForms (ι : PrimePadicIso) (ϑ : D.MFoldTwist)
    (hϑ : Nat.Coprime ι.1 ϑ.normQ) : γ ϑ • D.Θ ϑ y ∈ integralForms ι.place
  normSqAt_lift_le (σ : ℂ ≃+* ℂ) : (D.Θ 1 y).normSqAt σ ≤ exp (2 * D.x₁ ^ 2 * D.b ^ 2)
```
These auxiliary forms serve in Theorem C to extend any nearly-spanning linearly independent tuple $y : \mathrm{Fin}\,n \to \text{targetForms}$ to a full basis $(y, z)$ of `D.targetForms` at controlled $p$-adic scaling $\gamma(\vartheta)$ and archimedean cost.

---

## 3. Theorem A: Exact Signatures and Dependency Trace

**Location:** `New/Reduction/ShortAndEnough.lean`

### 3.1 Exact Lean Signatures

* **Theorem A (a) (`span_short_integralRamified_eq_top`, L254–257):**
  ```lean
  theorem span_short_integralRamified_eq_top :
      span ℂ {φ ∈ D.integralRamified | ∀ (s : D.chosenGL) (σ : ℂ ≃+* ℂ),
        (D.Θ 1 (D.normalizedPoincare s φ)).normSqAt σ ≤
          exp (D.mainAmount - D.m * D.totalRemainder + D.f * D.a * D.logB ^ 4)} = ⊤
  ```
* **Theorem A (b) (`indexLe_normalizedPoincare`, L373–375):**
  ```lean
  theorem indexLe_normalizedPoincare (t : Finset D.chosenGL) {n : ℕ} {y : Fin n → D.targetForms}
      (hy : ∀ i : Fin n, ∃ s ∈ t, y i ∈ D.normalizedPoincare s '' D.integralRamified) :
      D.targetLattice.IndexLe y (#t * finrank ℂ D.ramifiedSourceForms * (2 * D.errorUnit))
  ```
  where `D.normalizedPoincare s := (D.invGainFactor : ℂ) • (D.goodPoincare s ∘ₗ D.scaledInclusion)` with `D.scaledInclusion` scaling by `(D.seesawConst⁻¹ : ℂˣ)` and `D.goodPoincare s` $= |\mathsf{G}| e_0 s \mathcal{P}$.

### 3.2 Proof Dependencies and Cancellation Chain

```mermaid
flowchart LR
    SC["ShortColumns.lean<br/>span_isShort_ramifiedSourceForms_eq_top"] --> THMA_A["Theorem A (a)"]
    SEESAW["SeesawIdentity.lean<br/>seesaw_identity"] --> THMA_A
    SEESAW --> THMA_B["Theorem A (b)"]
    ASIZE["ArchimedeanSize.lean<br/>weylNormSq_compositeLift_le<br/>normSqAt_goodProjTranslate_le"] --> THMA_A
    LOC["LocalDivisibility.lean<br/>exists_err_gaugeLe_compositeLift"] --> THMA_B
    LOC --> ASIZE
    EDT["ElementaryDivisorTheorem.lean<br/>FrobeniusCycle.elementary_divisors"] --> LOC
    DIV["Derivatives/Divisibility/Count.lean<br/>& Vacuum/Divisibility.lean"] --> LOC
```

1. **Short spanning source forms (`New/UpperBound/Size/ShortColumns.lean` L981–1011):** `span_isShort_eq_top` builds an `exp(errorUnit)/4^f`-short spanning set of `D.SourceForm` via lattice short bases (`Lib/Adelic/Reduction/FirstMinimumShortBases`). Applying the ramifying product $D.\text{ramifyingOp}\,\mathrm{univ} = \prod_{w \mid \pi_N}(1 - z_w)$ multiplies archimedean norm by at most $4^f$, proving `span_isShort_ramifiedSourceForms_eq_top` (`B = exp errorUnit`).
2. **Seesaw identity (`New/UpperBound/Seesaw/SeesawIdentity.lean` L624–660):** Unfolds the Poincaré map $\mathcal{P}$ into `compositeLift` along the definite upper chain $X_0 \to \cdots \to X_m$ without introducing new denominators away from `ϑ.normQ`:
   `lowerChain ϑ (poincareAt g t φ) = c • compositeLift ϑ Ψ φ` for a fixed $c \in \mathbb{C}^\times$ (`seesawConst`) and an admissible `IsChainDatum ϑ Ψ`.
3. **Inert-prime divisibility, exceptional small primes, and $N$-adic saving (`New/UpperBound/Divisibility/LocalDivisibility.lean` L494–526):** `exists_err_gaugeLe_compositeLift` supplies `err p ≥ 0` (`err p = 0` for split primes and $p \ge x_1$, $\sum \mathrm{err}\,p \cdot \log p \le \mathrm{errorUnit}$) and submodules $S \le M := D.\text{integralSourceForms} \cap D.\text{ramifiedSourceForms}$ of colength $p^l$ ($l \le \mathrm{err}\,p \cdot \dim \text{SourceForm}$) such that for every twist $\vartheta$ with $(p, \vartheta.\mathrm{normQ}) = 1$ and chain datum $\Psi$,
   `GaugeLe 1 (p ^ (err p - D.gain p)) (compositeLift ϑ Ψ φ)`.
   * *Split & large non-split primes ($p \ge x_1$):* Divisibility `D.gain p` follows directly from CM normal-form Schur-jet valuation bounds (`Derivatives/Divisibility/Count.lean`, `FormalGroup/ThetaProducts.lean`).
   * *Small non-split primes ($p < x_1$):* Potential per-lift collisions are overcome by `IsMarked` Hecke operators whose elementary divisors are bounded by `ElementaryDivisorTheorem.lean` (`FrobeniusCycle.elementary_divisors`, via Stepanov root lemma + Pieri defect counts).
   * *Auxiliary prime $N$:* Gains the linear excess (`D.m * D.f * D.b` colength bound) needed to offset the jet-vs-prime-sum gap at `M` vs `Ω`.
4. **How Theorem A(a) cancels gains (`ShortAndEnough.lean` L258–287):**
   * Combining `h_size σ` ($\le \exp(\text{errorUnit})$), `weylNormSq_compositeLift_le` (`ArchimedeanSize.lean` L436: adds `mainAmount - m * totalRemainder + 2 * ∑_{smallNonsplit} gain p * log p + errorUnit`), and `normSqAt_goodProjTranslate_le` (`ArchimedeanSize.lean` L526: adds $x^{99}$ for $|\mathsf{G}| e_0 s$ and class count) bounds `normSqAt (Θ₁ (projectedPoincare s φ)) σ`.
   * Multiplying by `D.invGainFactor` ($c_B$, `normSqAt_normalizedPoincare` L231) shifts the log squared norm by $2 \log c_B$, which **cancels** $2 \sum_{p \in \text{smallNonsplit}} D.\text{gain}\,p \cdot \log p$ up to $2 b + 4\,\mathrm{errorUnit} + x^{99} \le f a \log^4 b$, leaving `D.mainAmount - D.m * D.totalRemainder + f a log⁴ b`.
5. **How Theorem A(b) bounds the index (`ShortAndEnough.lean` L304–379):**
   * `c_B = D.invGainFactor` has $\ell$-adic norm $\ell^{-\mathrm{gainExponent}(\ell)}$ (`norm_invGainFactor`), neutralizing $\ell^{-\mathrm{gain}(\ell)}$ in `exists_err_gaugeLe_compositeLift`. Thus `s 𝔭 = D.normalizedPoincare s` maps a submodule of colength $\ell^j$ ($j \le \mathrm{err}(\ell) \cdot \dim \text{SourceForm} \le 2\,\mathrm{err}(\ell) \cdot \dim \text{ramifiedSourceForms}$) into `D.targetLattice.integralVectors ι`. Summing over $s \in t$ via `TwistedLattice.indexLe_card_mul` yields `#t * finrank ℂ D.ramifiedSourceForms * (2 * D.errorUnit)`.

---

## 4. Theorem B: Exact Signature and Dependency Trace

**Location:** `New/Reduction/ShortAndEnough.lean`

### 4.1 Exact Lean Signature

* **Theorem B (`enough_forms`, L448–452):**
  ```lean
  theorem enough_forms :
      0 < D.targetDim ∧
      ∃ t : Finset D.chosenGL,
        #t * finrank ℂ D.ramifiedSourceForms ≤ 5 * D.targetDim * log (1 + 2 * D.b ^ 2) ∧
        (1 - 4 / D.b ^ 2) * D.targetDim ≤ finrank ℂ ↥(⨆ s ∈ t, (D.normalizedPoincare s).range)
  ```

### 4.2 Proof Dependencies

```mermaid
flowchart LR
    EQM["Multiplicities/EqualMultiplicities.lean<br/>targetDim_eq_finrank_goodForms_spaceW"] --> STHM["SpanningTheorem.lean<br/>isSpread_goodPoincare"]
    BES["Bessel/FillingData.lean &<br/>Appendix/DiscreteSeries/Periods.lean"] --> UNF["Unfolding/Moments.lean<br/>isNearIsometry & sum_hilbertSchmidtNorm_sq_le"]
    REM["RemainingTerms/Sum.lean &<br/>MainTerm/EnergyEstimate.lean"] --> UNF
    UNF --> STHM
    FEW["FewTranslates.lean<br/>isSpread_of_second_moment<br/>IsSpread.exists_few_le_finrank_iSup_range"] --> STHM
    STHM --> THMB["Theorem B: enough_forms"]
    FEW --> THMB
    RAM["ShortColumns.lean<br/>le_finrank_ramifiedSourceForms"] --> THMB
```

1. **Unfolding the second moment (`New/Spanning/Unfolding/Moments.lean`):** Given `HasAmplitudeBlocks` (verified for `D.scaledPoincare` in `SpanningTheorem.lean` L168 using filling data from `Bessel/FillingData.lean` and stationary Bessel vectors from `Appendix/DiscreteSeries/Periods.lean`), `Moments.lean` proves:
   * Near-isometry in mean square (`isNearIsometry_piTensorElem_comp`, error $5 b^{-4} \le (8 b^2)^{-1}$ after bounding bad finite-field types via `MainTerm/BadTypes` and `Unfolding/Moments` `sum_norm_reducedCharMean_sq_le`);
   * Global second moment (`sum_hilbertSchmidtNorm_sq_le` $\le (1 + 9 b^{-4}) D_{\mathrm{main}}$), bounding non-agreeing/degenerate double cosets by `RemainingTerms/Sum.lean` (Bombieri–Vaaler Siegel's lemma) and main big-cell terms by `MainTerm/EnergyEstimate.lean` (Kloosterman sieve + `GlobalSieve.lean`).
2. **Canceling `besselDegree * mass` (`SpanningTheorem.lean` L93–100, L288–304):** `targetDim_le_card_mul_besselDegree_mul_mass` bounds $D.\mathrm{targetDim} \le |\mathsf{G}| \cdot \mathrm{deg} \cdot \mathrm{mass}(E, r)$, canceling the denominator $\mathrm{deg}\cdot\mathrm{mass}$ of `mainSecondMoment` $= D_X^2 / (\mathrm{deg}\cdot\mathrm{mass})$.
3. **Spreading of translates (`FewTranslates.lean` L320 & `SpanningTheorem.lean` L339):** `isSpread_of_second_moment` converts the near-isometry + second-moment inequality into `isSpread_goodPoincare : IsSpread D.goodPoincare (3 / 2 * (8 * D.b ^ 2)⁻¹)`.
4. **Greedy selection & passing to ramified source forms (`FewTranslates.lean` L479 & `ShortAndEnough.lean` L410–442):**
   * `IsSpread.exists_few_le_finrank_iSup_range` yields $t \subseteq D.\mathrm{chosenGL}$ with `#t * dim SourceForm ≤ 5/2 * (1 + log (b^2 / 2)) * D.targetDim ≤ 5 * D.targetDim * log (1 + 2 b^2)` and `(1 - 2 / b²) * D.targetDim ≤ dim(⨆ s ∈ t, (D.goodPoincare s).range)`.
   * Passing from `D.SourceForm` to `D.ramifiedSourceForms` via `finrank_biSup_range_le` loses at most `#t * dim(ramifyingOp.ker) ≤ #t * (f / (N - 1)) * dim SourceForm ≤ b^{-8} * 5 log(1 + 2 b^2) * D.targetDim ≤ (2 / b²) * D.targetDim`, yielding the final `(1 - 4 / b²) * D.targetDim` coverage.

---

## 5. Theorem C: Exact Signature and Dependency Trace

**Location:** `New/Determinant/Twist/LongForms.lean`

### 5.1 Exact Lean Signature

* **Theorem C (`integral_forms_long`, L214–217):**
  ```lean
  theorem integral_forms_long {n : ℕ} {y : Fin n → D.targetForms} {δ c : ℝ}
      (hy : LinearIndependent ℂ y) (hn : (1 - 4 / D.b ^ 2) * D.targetDim ≤ n)
      (hδ : D.targetLattice.IndexLe y δ) (hc : D.targetLattice.CovolumeLe y c) :
      D.targetDim * (D.mainAmount - 3 * (D.f * D.a * D.logB ^ 4)) ≤ c + 2 * δ
  ```

### 5.2 Proof Architecture and Four-Branch Dependency Graph

```mermaid
flowchart TD
    AUX["SpanningForms.lean<br/>exists_span_short_lifts_eq_top<br/>-> LongForms.exists_span_isAuxiliaryForm_eq_top"] --> EXT["Basis extension (y, z)<br/>mul_completion_cost_le<br/>n'(2x₁²b²+b) <= d b"]
    CH["ChainNorms.lean & NormOfChain.lean<br/>exists_isTriangle, chainDeterminant_pos<br/>exists_chainDeterminant_pos_and_div_chainDeterminant_one_eq"] --> VOL["LongForms.lean<br/>heightLe_chainDeterminant_one_div"]
    CMP["OneLift/ComparisonOperator/* & FalseLifts/*<br/>ThreeExchanges, PeriodsOfFalseLifts, GluingMaps"] --> LVH["OneLift/LiftVolumeHeight.lean<br/>isComparisonOperator_comparisonOp<br/>heightLe_liftDeterminant_ratio"]
    HEC["OneLift/HeckeValues/* & Derivatives/Sharpness/*<br/>CharacterLiftNorm, TwistedValueHeights<br/>heightLe_inv_heckeValueProd_div"] --> LVH
    LVH --> SINGLE["LongForms.lean<br/>exists_hasSmallRatios_heightLe_liftDeterminant_div"]
    GAL["Congruences/GaloisRepresentations/*<br/>RowsFromEigensystems<br/>exists_isMainSummand_descentPair"] --> FIT["Congruences/FitTwistsExist.lean<br/>exists_isRegularFamily"]
    RIB["Congruences/FirstOrder/DenominatorBound.lean<br/>denominatorLe_clearingBound"] --> FIT
    SEL["Congruences/Selmer/TwistingTheorem.lean & Lifting/*<br/>exists_mFoldTwist_hasDivisibleSelmerLengthLe<br/>hasCupExponent_of_isTameType"] --> FIT
    FIT --> SINGLE --> VOL
    EXT --> PROD["TwistedLattice.covolume_add_index_nonneg<br/>(Product formula on targetLattice)"]
    VOL --> PROD
    PROD --> THMC["Theorem C: integral_forms_long"]
```

Let us trace all four branches feeding `TwistedLattice.covolume_add_index_nonneg` inside `integral_forms_long`:

1. **Branch 1 — Auxiliary Basis Completion (`SpanningForms.lean` L773 $\to$ `LongForms.lean` L59, L120):**
   * `AuxiliaryForms/LastPath.lean` + `SpanningForms.lean` build spanning auxiliary forms on $Y_0$ whose twisted chain lifts `lowerChainAtLevel ϑ` are $\ell$-adically integral away from `ϑ.normQ` once scaled by `scalar ϑ` (of modulus $|Q|^{e/2} \prod_{i,j<m} \mathrm{turnRatio}_{ij}(\vartheta)$) and have untwisted archimedean norm $\le \exp(x^{202} b^2)$.
   * Applying `D.goodProjTranslate 1` gives `exists_span_isAuxiliaryForm_eq_top`: `targetForms` is spanned by `IsAuxiliaryForm γ` forms with $\gamma(1)=1$ and `normSqAt_lift_le` $\le \exp(2 x_1^2 b^2)$.
   * `y : Fin n → targetForms` extends to a basis `(y, z)` of cardinality $d = n + n'$. Because $n \ge (1 - 4/b^2)d$, $n' \le 4d/b^2$, so `mul_completion_cost_le` bounds $n'(2 x_1^2 b^2 + b) \le d \cdot b$.

2. **Branch 2 — Chain Determinant Factorization (`ChainNorms.lean` L590 $\to$ `NormOfChain.lean` L419 $\to$ `LongForms.lean` L162, L180):**
   * `ChainNorms.exists_isTriangle` establishes the upper/lower theta-lift commutation triangle across $(i, n)$ (via `Exchange/OneSquare.lean`, `TheoremForPartners.lean`, `ExplicitMatching.lean`, proved from convergent-range Siegel–Weil, Rallis tower descent, and strong approximation).
   * `NormOfChain.exists_chainDeterminant_pos_and_div_chainDeterminant_one_eq` proves injectivity ($Z(\vartheta) > 0$, $Z_j(\vartheta) > 0$) and the exact Gram-determinant factorization:
     $$\frac{Z(1)}{Z(\vartheta)} = \Bigl(\mathrm{Nm}(Q)^{e/2}\prod_{1\le i<j\le m}\mathrm{quotientRatio}_{ij}(\vartheta)\Bigr)^{-d} \prod_{j=1}^{m}\frac{Z_j(1)}{Z_j(\vartheta)}.$$
   * Under `HasSmallRatios θ` (`FitTwists.lean`), the $m^2 t$ inverse ratios $\mathrm{quotientRatio}_{ij}(\theta_\iota)^{-1}$ have total height $\le m^2 t x_1 \le b$, so the prefactor contributes height $\le d \cdot b$ (`heightLe_chainDeterminant_one_div`). Similarly $|\gamma(\theta_\iota)|^{-2}$ contributes height $\le b$ (`n' b ≤ d b` already inside `mul_completion_cost_le`).

3. **Branch 3 — Single-Lift Comparison Operator & Rank-1 $L$-Value Heights (`LiftVolumeHeight.lean` L554, L729):**
   * For each $1 \le j \le m$: `ThreeExchanges.lean` builds the carrier form via three exchange steps; `GluingMaps.lean` constructs integral gluing maps `glue j ϑ` orthogonal to false lifts (`PeriodsOfFalseLifts.lean`) satisfying `twistFactor j ϑ • (glue j ϑ).adjoint ∘ₗ goodLift ϑ j = periodLift j` (with `periodLift_injective`); `LiftVolumeHeight.lean` defines `comparisonOp j ϑ` and proves:
     $$Z_j(\vartheta) \cdot \det(\mathrm{liftCompression}\,(\mathrm{comparisonOp}\,j)\,\vartheta) = C \cdot \left(\frac{\mathrm{heckeValueProd}\,j\,\vartheta}{\mathrm{heckeValueProd}\,j\,1}\right)^d.$$
   * Under an $\iota$-regular twist family (`IsRegularFamily θ`), `ClearsProjection` bounds the $\ell$-adic norm of $\det(\mathrm{liftCompression}\,j\,\theta_\iota)$ by $\exp(d \cdot r \cdot \beta_\ell)$, while `TwistedValueHeights.heightLe_inv_heckeValueProd_div` (using `CharacterLiftNorm` Rallis formula + `Sharpness` integral test forms + `HasDenominatorsLe.mainPair`) gives `HeightLe (10 m x₁ + k (6 denominatorBudget - directionAmount))` for the inverse `heckeValueProd` ratio.
   * Multiplying and summing yields `heightLe_liftDeterminant_ratio` (`HeightLe` $\le d k (\log b \cdot \mathrm{denominatorBudget} - \mathrm{directionAmount}) = d (f a \log^4 b / m - k \cdot \mathrm{directionAmount})$). Summing over $1 \le j \le m$ makes `m * k * directionAmount = mainAmount`!

4. **Branch 4 — Regular Family Construction via Galois, Selmer & Ribet (`FitTwistsExist.lean` L517):**
   * `RowsFromEigensystems.exists_isMainSummand_descentPair` attaches $r$-dimensional $\ell$-adic main summands (`Lib/GaloisRep/Main/AllRanks`) to all good eigenforms on $W_m$ (plus $1$-dimensional main summands for rank-1 main pairs).
   * `TwistingTheorem.exists_mFoldTwist_hasDivisibleSelmerLengthLe` constructs for each `PrimePadicIso` $\iota = (\ell, \iota_\ell)$ an $m$-fold anticyclotomic twist $\tau$ (ramified at auxiliary primes disjoint from $\ell, p_0, p_1, N$) whose powers $1 \le j \le m$ simultaneously keep every crystalline Selmer group short (`twistError ℓ D`) and keep inverse $L$-value ratios $\ell$-adically $\le \ell^{\mathrm{twistError}}$.
   * `DenominatorBound.denominatorLe_clearingBound` turns short Selmer groups + cup-orthogonality bounds (`CupOrthogonalityBounds.lean`) + Taylor–Wiles tied primes (`TrianglePrimes.lean`) into `DenominatorLe` with exponent `clearingBound D ℓ * log ℓ` (clearing `chosenGroupOrder` without invoking Vandiver's conjecture), assembled into `New.exists_isRegularFamily` (with `∑ ℓ ∈ T, twistError ℓ D * log ℓ ≤ D.x₁` and `∑ ℓ ∈ T, (clearingBound D ℓ + padicValNat ℓ |StdClasses|) * log ℓ ≤ D.denominatorBudget`).

### 5.3 Final Arithmetic Assembly in `integral_forms_long` & `star_inequality`

In `LongForms.lean` (L239–248), `TwistedLattice.covolume_add_index_nonneg` sums all bounds into:
$$0 \le c + 2\delta + n'(2 x_1^2 b^2 + b) + d\,(b + f a \log^4 b - \mathrm{mainAmount}),$$
and since $n'(2 x_1^2 b^2 + b) \le d b$ and $d b \le d (f a \log^4 b)$, rearranging yields **Theorem C**:
$$d\,(\mathrm{mainAmount} - 3 f a \log^4 b) \le c + 2\delta.$$

Finally, inside `star_inequality` (`MainInequality.lean` L104–156), taking $n$ independent vectors spanning $\bigsqcup_{g\in t} \mathrm{normalizedPoincare}\,g\,(\mathrm{short})$ gives $(1 - 4/b^2)d \le n \le d$:
* **Upper side (Theorems A & B):** $c = n(\mathrm{mainAmount} - m\,\mathrm{rem} + f a \log^4 b)$ and $2\delta = 20\,d\log(1+2b^2) f a \log^3 b$.
* **Cancellation:** Since $n \le d$ and $\mathrm{mainAmount} + f a \log^4 b \ge 0$, $n(\mathrm{mainAmount} + f a \log^4 b) \le d(\mathrm{mainAmount} + f a \log^4 b)$, so subtracting from Theorem C eliminates `d * mainAmount`:
  $$n\,(m\,\mathrm{totalRemainder}) \le d\,(4 f a \log^4 b + 20\log(1+2b^2) f a \log^3 b) \le \frac{n}{2} \cdot 2\,\mathrm{err} \le n\,(f a \log^5 b).$$
Dividing by $n > 0$ proves `D.m * D.totalRemainder ≤ D.f * D.a * D.logB ^ 5`.
