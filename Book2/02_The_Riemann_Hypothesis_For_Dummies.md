# Self-Contained Compact Rule/Socket & Vectorized Node-Graph Encoding
## Source Manuscript: *Arithmetic Witness Construction, Scale Reduction, and Windowed Mellin Zero Exclusion*
**Author:** Jon Poplett  
**Date:** November 26, 2026 (Revised December 3, 2026; Encoding Updated December 12, 2026)  
**Format Version:** Seeds-of-Logic / Universal Proof Selection Network (SL-UPSN v1.1)  
**Completeness Guarantee:** Every definition, parameter, constant, equation, proposition, lemma, remark, theorem, proof step, case split, exception boundary, and bibliographic dependency from the source `.tex` document is encoded below with zero omissions.

---

# PART 0: SELF-DESCRIBING SPECIFICATION (INTERPRETATION MANUAL)

This document is **self-interpreting**. Any human reader, formal verifier, or automated Python/Lean runner must parse all subsequent parts strictly according to the grammar, semantics, vector schema, and audit rules defined in this part.

## 0.1 Identifier Grammar (BNF)

Every structural unit is uniquely addressed by either a **Rule Identifier** or an **Exception Identifier**:

```ebnf
RuleID       ::= "@(" PrimaryID "(" RuleType ")" Priority ExceptionList ")"
ExceptionID  ::= "@(E" PrimaryID "(" RuleType ")" Priority ExceptionList ")"

PrimaryID    ::= "AWC"              (* Arithmetic Witness Construction root *)
               | "ScaleRed"         (* Section 2: Scale Constraints & Balance Reduction *)
               | "HostField"        (* Section 3: Trivial-Level Host, Centering, Twists *)
               | "MellinWit"        (* Section 4: Mellin Transforms of G and G_d *)
               | "PowerSum"         (* Section 5: Localized Windowed Mellin Pole Exclusion *)
               | "RHCriteria"       (* Section 6: Cofinal-Window RH Criteria *)
               | "ExtLit"           (* External Published Literature Sockets *)

RuleType     ::= "RP"               (* Primary Root / Global Frame *)
               | "DEF"              (* Definition / Parameter Binding *)
               | "PRERF"            (* Pre-Exception Fundamental Rule: can be overridden *)
               | "RF"               (* Fundamental Rule / Core Lemma / Proposition / Theorem *)
               | "STEP"             (* Proof Sub-Step / Calculation / Case *)
               | "REM"              (* Structural Constraint / Remark *)
               | "GATE"             (* Conditional Exception or Threshold Gate *)
               | "AUDIT"            (* Closure Audit & Repair Router *)

Priority     ::= [0-9][0-9]         (* Two-digit execution/dependency priority within PrimaryID *)
ExceptionList::= "E"                (* No attached exception overrides *)
               | "E" ExceptionRef+  (* One or more ExceptionIDs that may override/refine this rule *)
ExceptionRef ::= PrimaryID RuleType Priority "E"
```

* **Standalone vs. Co-located Exception Placement:** An exception block `@(E...)` referenced by an `ExceptionRef` on a `PRERF` rule may appear in either of two equivalent forms:
  1. **Standalone exception node (`Pri(E) < Pri(PRERF)`):** Defined as an earlier graph node whose truth value/projection feeds the `PRERF` node via `⇒` (e.g. `@(EMusic(GATE)02E)` feeding `@(Music(PRERF)03EMusicGATE02E)` in the companion primer).
  2. **Co-located inline exception (`Pri(E) = Pri(PRERF)`):** Bundled inside the same graph node `Nxx` immediately below its `PRERF` derivation (e.g. `N14`, `N15`, `N27`, `N30`, `N35`), where the base `PRERF` bound is established first and the inline `@(E...)` gate/step refines or filters it before emitting downstream edges.

## 0.2 Compact Symbolic Operator Vocabulary (Natural Format)

Every compact rule block uses the following exact, unambiguous operators:

| Token | Name | Exact Semantic Meaning |
| :--- | :--- | :--- |
| `$.` | Root Anchor | Reference to the active primary frame / scale context (e.g. `(x, ε)` or `(Y, ε)` or `(σ, θ)`). |
| `$.PK` | Summary Interface Anchor | Binds an executive-summary interface frame exposing cross-section parameters, witness pairs, and routes (`N01`, `N02`). |
| `@@(addr)` | Node / Tier Pointer | Directed reference to a graph node ID (`N00`–`N99`), equation tag, or tier level (`1`, `2`, `4`, `16`). |
| `nn` | Interface Slot Suffix | Marks a numbered section-interface address `@@(sec)nn` prior to local sub-frame binding `=sub$.` (`N01`, `N02`). |
| `=sub$.` | Local Sub-Frame | Introduces derived local variables/definitions scoped inside the active anchor `$.`. |
| `=subX$.` / `subX$.` | Exception Sub-State | Introduces an exceptional / excluded subset, contradiction branch, or error-term split (bound as `=subX$.` or inline after `$.` as `$. subX$.`, e.g. `N35`, `N53`, `N63`). |
| `{} $. proj()--` | Exception Projection Header | Projects the active parameter space onto an exceptional/complement branch prior to `subX$.` bad-set exclusion (`N35`). |
| `=subX2$.` | Collective / Merged Sub-State | Normalizes/merges multiple characters, cosets, or dyadic blocks into a unified bound or identity. |
| `!!execTnnn` | Execution Trigger | Activates a proof-construction stage (`T100` = local/algebraic, `T200` = analytic/spectral, `T300` = global closure/contradiction). |
| `ls[...]` | Local Register | Finite collection or local expression under direct evaluation (e.g. terms in `ℰ`, finite ramp sum). |
| `ms[...]` | Merged Register | Aggregated analytic object across characters, dyadic blocks, or contour segments. |
| `ns{...}` | Closure Register | Target set/domain on which global conclusion holds (e.g. `𝒫_good(Y)`, `D(σ, Δ_0)`, critical strip). |
| `laoo*` | 1st-Order Iteration | Single-pass summation, termwise division, or elementary inequality chain. |
| `laoo**` | 2nd-Order Iteration | Dyadic decomposition, contour shifting, double sum, or Cauchy–Schwarz aggregation. |
| `laoo***` | 3rd-Order Iteration | Asymptotic limit / cofinal-window contradiction / power-sum divergence closure. |
| `/guard` | Domain / Tail Guard | Explicit domain constraint or asymptotic threshold required for the rule to fire (e.g. `/0<ε<1/52`). |
| `If ... Then:` | Exception / Threshold Gate | Boolean mathematical condition controlling override, tail dominance, or contradiction closure. |
| `Else -> RouteRepair(...)` | Repair Router | Maps an audit failure class to the exact upstream node requiring repair. |
| `[[C:id]]` | Closed Internal Node | Proved completely inside this manuscript from definitions + prior closed nodes (no external literature needed). |
| `[[E:id]]` | External Literature Socket | Published theorem imported from the bibliography (Part 7); explicit contract with hypotheses and conclusion. |
| `<<S:id>>` | Conditional Premise Socket | External hypothesis supplied by a caller/downstream user (e.g. cofinal window bounds in Thm. 6.1 / Thm. 6.4). |

## 0.3 Vectorized Node-Graph Schema

Every node `Nxx` carries an explicit 6-coordinate routing vector:

```text
V(Nxx) = [ClaimShape, Material, Tool, Priority, ClosureStatus, InEdges -> OutEdges]
```

*(Domain-generic primer aliases: `[ClaimShape, Subject/Material, Operation/Tool, Order/Priority, ClosureStatus, InEdges -> OutEdges]`; parsers accept both ASCII `->` and Unicode `→` in vector link specifications.)*

* **`ClaimShape`** ∈ `{Root, Def, Universal, Existential, Implication, Biconditional, Equality, Nonexistence, Bound, Gate, Audit}`
* **`Material`** ∈ `{Meta, RealAlg, NumberTheory, GaloisAlg, AnalyticNT, ComplexAnalysis, MellinLaplace, Sieve, HarmonicPowerSum}`
* **`Tool`** ∈ `{Direct, TermwiseAlg, Rounding, CRT_PNT, QuadRecip, Chebyshev, DiffLipschitz, Orthogonality, ZeroDensity, ContourShift, ZeroFreeRegion, FubiniLaurent, PositivePowerSum, CauchySchwarz, ApproximateFE, Contradiction, FunctionalEq, ClosureCheck}`
* **`Priority`** ∈ `0..99`: Strict topological partial order on deduction and exception edges (`A → B` and `A ⇒ B` strictly satisfy `Pri(A) < Pri(B)`). A node may only consume deduction outputs from strictly lower-priority nodes or explicitly listed external/premise sockets; when a higher-priority concrete construction instantiates an abstract hypothesis socket of an earlier unconditional algebraic reduction (specifically `N28 ↦ N15`), the link is typed as a **Socket Instantiation** edge `↦` (`0.4`) rather than a deduction edge `→`.
* **`ClosureStatus`** ∈:
  * `CLOSED_INTERNAL`: Unconditionally proved inside the paper using only definitions, real/complex analysis from first principles, and earlier `CLOSED_INTERNAL` nodes (zero external literature sockets, including zero reliance on classical $L$-function continuation/nonvanishing; see `[[E:EXT0]]`).
  * `CLOSED_MOD_EXT(EXTk,...)`: Unconditionally proved inside the paper assuming only the listed external published literature sockets `[[E:EXTk]]` (where `EXT0` denotes baseline textbook analytic continuation, functional equation, and $\mathrm{Re}\,s \ge 1$ nonvanishing of $\zeta(s)$ and Dirichlet $L(s,\chi)$, separated cleanly from specialized sockets `EXT1`–`EXT10`).
  * `CONDITIONAL(<<S:...>>, EXTk,...)`: Proves an exact implication `<<S:...>> => Target` assuming listed external literature sockets.
  * `EXTERNAL_SOCKET`: Cited published theorem from Part 7 (not proved inside this `.tex`).
  * `USER_PREMISE_SOCKET`: Hypothesis of a conditional criterion (Theorems 6.1 and 6.4).

## 0.4 Edge Semantics

* `A → B` (**Direct Deduction**): Output of `A` feeds hypothesis/definition of `B` (requires `Pri(A) < Pri(B)` when `A` is an internal node).
* `A ⇒ B` (**Exception Override / Exclusion**): `A` identifies an exceptional subset or bad regime whose removal activates `B` (requires `Pri(A) < Pri(B)`).
* `A ⊣ B` (**Contradiction Closure**): `A` and `B` yield mutually inconsistent inequalities, refuting the contradiction hypothesis.
* `A ↦ B` (**Socket Instantiation**): Concrete expression/theorem `A` fills an abstract hypothesis socket of `B` without creating a deduction dependency from `A` into `B`'s proof (e.g. `N28 ↦ N15`).
* `A ↺ B` (**Repair Edge**): Audit failure at `A` routes back to `B`.

## 0.5 Deterministic Execution & Audit Algorithm

To interpret or execute this document:
1. Initialize the global frame `N00` and verify all parameter domain guards (`/guard`).
2. Traverse nodes in strict topological priority order (`N01` → `N69`).
3. At each node: check all `InEdges` are satisfied, verify `/guard` conditions, evaluate `If ... Then:` gates, and bind output facts to `@@(Nxx)`.
4. At `N99` (`AUDIT`): verify all 12 Closure Audit criteria (exact claim, assumptions, quantifiers, domains, cases, induction/well-foundedness, contradiction precision, biconditional directions, existence, empirical separation, acyclicity/no circularity, edge cases) and output the exact partition `{CLOSED_INTERNAL, CLOSED_MOD_EXT, CONDITIONAL, EXTERNAL_SOCKET, USER_PREMISE_SOCKET}`.

---

# PART 1: GLOBAL ROOT FRAME & EXECUTIVE SUMMARY (Section 1)

### Node `N00` — Root Document Frame
```text
@(AWC(RP)00E)
  $.root0 $.title["Arithmetic Witness Construction, Scale Reduction, and Windowed Mellin Zero Exclusion"]
  $.author["Jon Poplett"] $.date["2026-11-26; rev 2026-12-03"]
  $.pillars[
    P1 := @@(N10..N16)  (* Unconditional scale-balance reduction & integer-to-real interpolation *),
    P2 := @@(N20..N39)  (* Abelian host E_0, auxiliary primes (q,d), centering, 1-o(1) simultaneous twists *),
    P3 := @@(N40..N69)  (* Mellin transforms F, F_d, positive power-sum pole exclusion, cofinal-window RH criteria *)
  ].
```
* **Vector:** `[Root, Meta, Direct, 00, CLOSED_INTERNAL, {} -> {N01, N02, N10, N20, N24, N40, N50}]`

### Node `N01` — Section 1.1 Summary Interface (Normalized Scale Reduction Target)
```text
@(AWC(DEF)01E)
  $.PK @@(1.1)nn =sub$.
    params := (x >= 1, ε > 0, N_H > 0, h > 0, h_2 > 0, m > 0, k > 0, b > 0, a_E >= 0)
    (t, u, s_x, δ, B) := (x^ε, x^(ε/8), x^(1/2-ε), h_2/N_H, (1/2)*h*m*b*δ)
    (η_L, η_D, η_H, η_M, η_K) := (a_E/(2*x*b), N_H/(h_2*t), N_H/(2*h*u), s_x/m, k/(N_H^2*s_x))
    ℰ := h*a_E*(1 + m^2/k) + m*(2*N_H*m*b*t + h_2*k*b*t^2/N_H^2)
    summary_route := @@(N11) -> @@(N12) -> @@(N13) -> @@(N14) -> @@(N15) -> @@(N16).
```
* **Vector:** `[Def, RealAlg, Direct, 01, CLOSED_INTERNAL, {N00} -> {N10}]`

### Node `N02` — Section 1.2 Summary Interface (Mellin Transforms & Boxed RH Criteria)
```text
@(AWC(DEF)02E)
  $.PK @@(1.2)nn =sub$.
    unfiltered_witness := G(y)   [@@(N40)]   <->  F(z) = M[G](z)     [@@(N41)]
    filtered_witness   := G_d(y) [@@(N43)]   <->  F_d(z) = M[G_d](z) [@@(N44)]
    window_integral    := I_θ(f; U) := ∫_U^(3U/2) [e^(-θs) f(s)]_+ ds <= 1
    exclusion_disk     := D(σ, σ - θ) with σ > 2 + (2 - θ)/(e^(c_tail) - 1)
    boxed_criteria := {
      C1: <<S:Cofinal_G>>   (Cofinal G(y) <= y^α on [Y, Y^(3/2)])                  => RH [@@(N61)],
      C2: <<S:Cofinal_Rd>>  (Cofinal R_d(y) <= y^(α-1) on [Y, Y^(3/2)] ∀ adm. d)   => RH [@@(N69)]
    }.
```
* **Vector:** `[Def, MellinLaplace, Direct, 02, CLOSED_INTERNAL, {N00} -> {N40, N43, N50, N61, N69}]`

---

# PART 2: SECTION 2 — NORMALIZED SCALE CONSTRAINTS & BALANCE REDUCTION (`sec:scale-constraints`)

### Node `N10` — Normalized Scale Parameters & Ratio Definitions
```text
@(ScaleRed(DEF)10E)
  $.scale0 $.domain[/x >= 1, /ε > 0, /(N_H,h,h_2,m,k,b) > 0, /a_E >= 0]
  =sub$.
    t   := x^ε,        u   := x^(ε/8),     s_x := x^(1/2 - ε),
    δ   := h_2 / N_H,  B   := (1/2) * h * m * b * δ = h * m * b * h_2 / (2 * N_H),
    η_L := a_E / (2*x*b),
    η_D := 1 / (δ*t) = N_H / (h_2*t),
    η_H := N_H / (2*h*u),
    η_M := s_x / m,
    η_K := k / (N_H^2 * s_x),
    ℰ   := h*a_E*(1 + m^2/k) + m*(2*N_H*m*b*t + h_2*k*b*t^2 / N_H^2).
```
* **Vector:** `[Def, RealAlg, Direct, 10, CLOSED_INTERNAL, {N00, N01} -> {N11, N12}]`

### Node `N11` — Proposition 2.1 (`prop:bracket-reduction`): Scale Equivalence & Bracket Reduction
```text
@(ScaleRed(RF)11E)
  !!execT100 $. ls[η_L, η_D, η_H, η_M, η_K] $. @@(eq:scale-inequalities) laoo* $. /all_denominators_pos
  CLAIM_1 (Biconditional):
    (0 <= η_L <= 1) ∧ (0 < η_D, η_H, η_M, η_K <= 1)
    <=> (0 <= a_E <= 2*x*b) ∧ ((N_H/2)*x^(-ε/8) <= h) ∧ (x^(-ε) <= δ) ∧ (x^(1/2-ε) <= m) ∧ (k <= N_H^2 * x^(1/2-ε))
  PROOF_1: Multiply each ratio inequality by its strictly positive denominator (N_H,h,h_2,m,k,b,t,u,s_x > 0).

  CLAIM_2 (Exact Identity):
    ℰ / B = 4*t*η_L*η_D*(x/m + x*m/k) + 8*u*t^2*η_H*η_D*m + 4*u*t^2*η_H*(k/N_H^2)
  PROOF_2 (Termwise division by B = h*m*b*h_2/(2*N_H)):
    Term1: h*a_E*(1 + m^2/k) / B = (2*a_E/(m*b*δ))*(1 + m^2/k) = 4*t*(a_E/(2*x*b))*(1/(δ*t))*(x/m + x*m/k)
    Term2: 2*N_H*m^2*b*t / B     = 4*N_H*m*t/(h*δ)             = 8*u*t^2*(N_H/(2*h*u))*(1/(δ*t))*m
    Term3: (m*h_2*k*b*t^2/N_H^2)/B = 2*k*t^2/(h*N_H)           = 4*u*t^2*(N_H/(2*h*u))*(k/N_H^2).

  CLAIM_3 (`eq:bracket-bound`):
    If (η_L, η_D, η_H <= 1) AND (x >= 1) Then:
      t >= 1, u >= 1 => 4*t <= 4*u*t^2 <= 8*u*t^2 = 8*x^(17*ε/8)
      => ℰ / B <= 8 * x^(17*ε/8) * (x/m + x*m/k + m + k/N_H^2).
```
* **Vector:** `[Biconditional, RealAlg, TermwiseAlg, 11, CLOSED_INTERNAL, {N10} -> {N12, N13, N16}]`

### Node `N12` — Proposition 2.2(1) (`prop:scale-balance`): Even-Rounded Scales & Ratio Satisfaction
```text
@(ScaleRed(RF)12E)
  !!execT100 $. ls[m, k, N_H] $. @@(prop:scale-balance.1) laoo* $. /0<ε<1/52, /x>=1, /e_D>=0, /e_L>=0
  =sub$.
    A_0 := e_D + e_L + 3,
    m   := 2 * ceil(x^(1/2 - ε/16) / 2),
    k   := 2 * ceil(x^(9/2 + 10*ε) / 2),
    hyp := (N_H >= x^(2 + 8*ε)) ∧ (η_L, η_D, η_H <= 1) ∧ (E_err <= x^(A_0*ε) * ℰ).
  LEMMA_ROUND: ∀ v >= 1, v <= 2*ceil(v/2) < v + 2 <= 3*v.
  PROOF:
    Since x >= 1 and 0 < ε < 1/52 => 1/2 - ε/16 > 0, 9/2 + 10*ε > 0 => both arguments >= 1.
    => x^(1/2 - ε/16) <= m <= 3*x^(1/2 - ε/16)
    => x^(9/2 + 10*ε) <= k <= 3*x^(9/2 + 10*ε)
    => m >= x^(1/2 - ε/16) >= x^(1/2 - ε)  =>  η_M <= 1.
    => k / N_H^2 <= 3*x^(9/2 + 10*ε - 4 - 16*ε) = 3*x^(1/2 - 6*ε).
  If x^(5*ε) >= 3 Then:
    3*x^(1/2 - 6*ε) <= x^(1/2 - ε) => η_K <= 1.
```
* **Vector:** `[Bound, RealAlg, Rounding, 12, CLOSED_INTERNAL, {N10, N11} -> {N13, N16}]`

### Node `N13` — Proposition 2.2(2) (`eq:normalized-err`): Normalized Error Bound
```text
@(ScaleRed(RF)13E)
  !!execT100 $. ms[E_err/B] $. @@(eq:normalized-err) laoo* $. /from(N11,N12)
  PROOF (Substitute N12 bounds into N11 bracket bound):
    E_err / B <= 8 * x^((A_0 + 17/8)*ε) * (x/m + x*m/k + m + k/N_H^2)
      where:
        x/m     <= x^(1/2 + ε/16)
        x*m/k   <= 3 * x^(1 + 1/2 - ε/16 - 9/2 - 10*ε) = 3 * x^(-3 - 161*ε/16) <= 3 * x^(1/2 + ε/16)
        m       <= 3 * x^(1/2 - ε/16)                   <= 3 * x^(1/2 + ε/16)
        k/N_H^2 <= 3 * x^(1/2 - 6*ε)                    <= 3 * x^(1/2 + ε/16)
      Sum of 4 terms <= (1 + 3 + 3 + 3) * x^(1/2 + ε/16) = 10 * x^(1/2 + ε/16).
    Exponent check: A_0 + 17/8 + 1/16 = A_0 + 35/16 = e_D + e_L + 3 + 35/16 = e_D + e_L + 83/16.
    => E_err / B <= 80 * x^(1/2 + (e_D + e_L + 83/16)*ε).
```
* **Vector:** `[Bound, RealAlg, TermwiseAlg, 13, CLOSED_INTERNAL, {N11, N12} -> {N14, N15, N16}]`

### Node `N14` — Proposition 2.2(3): Abstract `ℋ(x)` Upper Bound & Tail Absorption Gate
```text
@(ScaleRed(PRERF)14EScaleRedGATE14E)
  !!execT100 $. ls[ℋ(x), 𝒟_out(x), Q_vol] $. @@(prop:scale-balance.3) laoo* $. /o>=1, /Q_vol=h*m*b, /B=Q_vol*δ/2
  HYP:
    𝒟_out(x) <= 4*o*x^(1/2 + ε)
    B * (ℋ(x) - 𝒟_out(x) - 4*x^(1/2 + ε)) <= E_err + 2*Q_vol/x
  PROOF:
    Divide by B > 0: 2*Q_vol/(B*x) = 4/(δ*x) <= 4*x^(ε - 1) <= 4*x^(1/2 + ε)  [using η_D <= 1, x >= 1].
    Since e_D + e_L + 83/16 > 1:
    ℋ(x) <= E_err/B + 𝒟_out(x) + 4*x^(1/2+ε) + 4/(δ*x)
          <= (80 + 4*o + 4 + 4) * x^(1/2 + (e_D + e_L + 83/16)*ε)
          = (4*o + 88) * x^(1/2 + (e_D + e_L + 83/16)*ε).
@(EScaleRed(GATE)14E)
  If x^(29*ε/16) >= 4*o + 88 Then:   (* since 7 - 83/16 = 29/16 > 0 *)
    ℋ(x) <= x^(1/2 + (e_D + e_L + 7)*ε).
```
* **Vector:** `[Implication, RealAlg, Direct, 14, CLOSED_INTERNAL, {N13} -> {N16}]`

### Node `N15` — Proposition 2.2(4): Witness `G(x)` Upper Bound & Tail Absorption Gate
```text
@(ScaleRed(PRERF)15EScaleRedGATE15E)
  !!execT100 $. ls[G(x), R(x), T_q, T_d, T_qd, P] $. @@(prop:scale-balance.4) laoo* $. /C_cmp>=0
  HYP:   (* abstract witness-bridge socket; concretely instantiated downstream via N28 ↦ N15 *)
    G(x) = R(x) - T_q(x) + T_d(x) + T_qd(x)
    P <= E_err
    |P/B - R(x)| <= C_cmp * x^(1/2 + 2*ε)
    |T_q(x)|, |T_d(x)|, |T_qd(x)| <= x^(1/2 + ε)
  PROOF:
    Since e_D + e_L + 83/16 > 2 and B > 0:
    G(x) <= P/B + |R(x) - P/B| + |T_q(x)| + |T_d(x)| + |T_qd(x)|
          <= E_err/B + (C_cmp + 3)*x^(1/2 + 2*ε)
          <= (C_cmp + 83) * x^(1/2 + (e_D + e_L + 83/16)*ε).
@(EScaleRed(GATE)15E)
  If x^(29*ε/16) >= C_cmp + 83 Then:
    G(x) <= x^(1/2 + (e_D + e_L + 7)*ε).
```
* **Vector:** `[Implication, RealAlg, Direct, 15, CLOSED_INTERNAL, {N13} (⇐↦ N28) -> {N16}]`

### Node `N16` — Section 2 Closure Node
```text
@(ScaleRed(RF)16E)
  ns{ScaleBalanceClosed} := {N11, N12, N13, N14, N15}  (* 100% unconditional algebra *).
```
* **Vector:** `[Audit, RealAlg, ClosureCheck, 16, CLOSED_INTERNAL, {N11, N12, N13, N14, N15} -> {N27, N99}]`

---

# PART 3: SECTION 3 — EXPLICIT TRIVIAL-LEVEL HOST, CENTERING, AND INDEPENDENT TWIST SELECTION (`sec:arithmetic-host`)

## 3.1 Auxiliary Primes, Galois Realization, and CM Splitting (`sec:host-realization`)

### Node `N20` — Host Field & Admissible Pair Definitions (`eq:admissible-pair`)
```text
@(HostField(DEF)20E)
  $.host0 $.domain[/0 < ε < 1/52, /x >= 1, /Y >= 2]
  =sub$.
    e_x    := integer >= 0 such that x^(2+8*ε) <= 2^(e_x) <= 2 * x^(2+8*ε),
    H_(e_x):= (ℤ / 2^(e_x+2) ℤ)^× / {±1},
    A_Y    := Y^(ε/5),
    Q_aux  := exp(A_Y),
    D_aux  := exp(A_Y * (log Y)^2),
    AdmissiblePair(q, d; Y) :=
      (q, d prime) ∧
      (q ≡ 3 (mod 8)) ∧ ((1/2)*A_Y < log q <= A_Y) ∧
      (d ≡ 7 (mod 16)) ∧ ((1/2)*A_Y*(log Y)^2 < log d <= A_Y*(log Y)^2) ∧
      (q | d + 1) ∧ (∀ prime p, 2 < p <= A_Y => p | d + 1),
    𝒫(Y)   := { (q, d) : AdmissiblePair(q, d; Y) }.
```
* **Vector:** `[Def, NumberTheory, Direct, 20, CLOSED_INTERNAL, {N00} -> {N21, N22, N23, N34}]`

### Node `N21` — Proposition 3.1(1) (`prop:host-realization`): Unconditional Existence of Admissible Pairs
```text
@(HostField(RF)21E)
  !!execT200 $. ls[q, M_aux, d] $. @@(prop:host-realization.1) laoo* $. /Y_large
  SOCKETS: [[E:EXT1_PNT_AP]], [[E:EXT2_Chebyshev]], [[E:EXT3_ThornerZaman]]
  PROOF:
    1. By [[E:EXT1_PNT_AP]] in 3 (mod 8), ∃ prime q ∈ (Q_aux^(1/2), Q_aux] for large Y.
       Since e^(A_Y/2) > A_Y, q > A_Y.
    2. Set M_aux := 16 * q * ∏_{2 < p <= A_Y} p.
       By CRT, ∃ reduced residue a (mod M_aux) with a ≡ 7 (mod 16) and a ≡ -1 (mod p') ∀ odd prime p' | M_aux.
    3. By [[E:EXT2_Chebyshev]], log M_aux = O(A_Y), so log(D_aux)/log(M_aux) >> (log Y)^2 -> ∞.
    4. Apply [[E:EXT3_ThornerZaman]] (Thm. 1.1, (1.7)-(1.8)) on (D_aux/2, D_aux]:
       positive main term with relative error -> 0 even with an exceptional zero;
       prime powers contribute O(D_aux^(1/2)), negligible vs. main term.
    5. Hence ∃ prime d ∈ (D_aux/2, D_aux] with d ≡ a (mod M_aux).
       For large Y, log(D_aux/2) > (1/2)*A_Y*(log Y)^2 => (q, d) ∈ 𝒫(Y).
```
* **Vector:** `[Existential, AnalyticNT, CRT_PNT, 21, CLOSED_MOD_EXT(EXT1,EXT2,EXT3), {N20, EXT1, EXT2, EXT3} -> {N22, N23, N34, N39}]`

### Node `N22` — Proposition 3.1(2): Galois Realization & Fundamental Discriminants
```text
@(HostField(RF)22E)
  !!execT100 $. ls[K, E_0, χ_q, χ_d, χ_q*χ_d] $. @@(prop:host-realization.2) laoo* $. /AdmissiblePair(q,d), /e_x>=0
  =sub$.
    K   := ℚ(ζ_(2^(e_x+2)))^+,
    E_0 := K(√(-q), √(-d)).
  CLAIM & PROOF:
    1. K is cyclic of degree 2^(e_x) with Gal(K/ℚ) ≅ H_(e_x), unramified outside 2.
    2. q ≡ 3 (mod 8), d ≡ 7 (mod 16), q | d+1 (so q ≠ d)
       => -q ≡ 5 (mod 8), -d ≡ 1 (mod 8), q*d ≡ 5 (mod 8): pairwise coprime fundamental discriminants.
    3. Every nontrivial subfield of ℚ(√(-q), √(-d)) contains one of ℚ(√(-q)), ℚ(√(-d)), ℚ(√(qd))
       and therefore ramifies at an odd prime => K ∩ ℚ(√(-q), √(-d)) = ℚ.
    4. => Gal(E_0/ℚ) ≅ H_(e_x) × (ℤ/2ℤ)^2.
    5. Associated primitive real Dirichlet characters χ_q, χ_d, χ_q*χ_d have conductors q, d, q*d;
       since q ≡ 3 (mod 8) and d ≡ 7 (mod 8), quadratic reciprocity gives:
       χ_q(n) = (-q/n) = (n/q),   χ_d(n) = (-d/n) = (n/d)   (∀ n >= 1).
```
* **Vector:** `[Equality, GaloisAlg, QuadRecip, 22, CLOSED_INTERNAL, {N20, N21} -> {N28, N33, N39}]`

### Node `N23` — Proposition 3.1(3): CM Splitting of Small Primes & `q` in `ℚ(√(-d))`
```text
@(HostField(RF)23E)
  !!execT100 $. ls[2, q, {2 < p <= A_Y}] $. @@(prop:host-realization.3) laoo* $. /AdmissiblePair(q,d)
  CLAIM: ∀ prime p' ∈ {2, q} ∪ {p prime : 2 < p <= A_Y}, χ_d(p') = 1 (p' splits in ℚ(√(-d))).
  PROOF:
    Case p' = 2: d ≡ 7 (mod 8) => (2/d) = 1.
    Case odd prime p' | d + 1: d ≡ -1 (mod p') and d ≡ 3 (mod 4), so quadratic reciprocity gives:
      (p'/d) = (-1)^(((p'-1)/2)*((d-1)/2)) * (d/p') = (-1)^((p'-1)/2) * (-1/p') = (-1)^(p'-1) = 1.
```
* **Vector:** `[Universal, NumberTheory, QuadRecip, 23, CLOSED_INTERNAL, {N20, N21} -> {N39, N99}]`

## 3.2 Exact Centering, Lipschitz Bounds, and Algebraic Reductions (`sec:centering`)

### Node `N24` — Ramp Sums & Centered Remainder Definitions
```text
@(HostField(DEF)24E)
  $.center0 =sub$.
    c_χ    := L'(1, χ) / L(1, χ)                    (for nonprincipal χ with L(1, χ) ≠ 0),
    S_χ(x) := ∑_{n >= 1} Λ(n) * χ(n) * (x/n - 1)_+,
    G(x)   := S_1(x) - x*log(x) + (1 + γ_E)*x,
    g_χ(x) := S_χ(x) + x*c_χ                        (χ ≠ 1),
    g_1    := G,
    Ψ(x)   := ∑_{n <= x} Λ(n).
```
* **Vector:** `[Def, AnalyticNT, Direct, 24, CLOSED_INTERNAL, {N00} -> {N25, N28, N29, N36}]`

### Node `N25` — Lemma 3.2(1)–(3) (`lem:lipschitz`): Chebyshev, Derivative, and Lipschitz Bounds
```text
@(HostField(RF)25E)
  !!execT100 $. ls[Ψ(x), ∂/∂w(w*g_χ(Y/w)), |G(y)-G(z)|, |g_χ(y)-g_χ(z)|] $. @@(lem:lipschitz.1-3) laoo*
  PART_1 (Chebyshev):
    By Legendre's formula, every prime power p^j ∈ (N, 2N] has floor(2N/p^j) - 2*floor(N/p^j) = 1
    => Ψ(2N) - Ψ(N) <= log(binom(2N, N)) <= 2*N*log(2).
    Dyadic sum: Ψ(2^r) <= (2^(r+1) - 2)*log(2); for 2^r <= x < 2^(r+1), Ψ(x) <= (4*log 2)*x <= 3*x (∀ x >= 0).
    Combining log(floor(x)!) = ∑_{n<=x} Λ(n)*floor(x/n) with Ψ(x) <= 3*x => ∑_{n<=x} Λ(n)/n = log(x) + O(1) (x >= 1).

  PART_2 (Derivative):
    For Y > 0, w > 0 off breakpoints Y/w ∈ ℤ:
      w*g_χ(Y/w) = ∑_{n<=Y/w} Λ(n)*χ(n)*(Y/n - w) + Y*c_χ   (χ ≠ 1)
      w*G(Y/w)   = ∑_{n<=Y/w} Λ(n)*(Y/n - w) - Y*log Y + Y*log w + (1+γ_E)*Y  (χ = 1)
    Differentiating:
      ∂/∂w (w*g_χ(Y/w)) = -∑_{n<=Y/w} Λ(n)*χ(n)  (χ ≠ 1)  |  Y/w - Ψ(Y/w)  (χ = 1)
    Modulus bound in both cases: <= max(Y/w, Ψ(Y/w)) <= 3*Y/w.

  PART_3 (Lipschitz):
    Off prime-power breakpoints (v >= 1):
      G'(v)   = ∑_{n<=v} Λ(n)/n - log v + γ_E = O(1)
      g_χ'(v) = ∑_{n<=v} Λ(n)*χ(n)/n + c_χ
    Integrating piecewise-smooth continuous functions between y, z >= 1 yields absolute constant C_d >= 0:
      |G(y) - G(z)|     <= C_d * |y - z|,
      |g_χ(y) - g_χ(z)| <= |y - z| * (log(max(y, z)) + C_d + |c_χ|).
```
* **Vector:** `[Bound, AnalyticNT, DiffLipschitz, 25, CLOSED_INTERNAL, {N24} -> {N27, N30, N36, N39}]`

### Node `N27` — Lemma 3.2(4): Integer-to-Real Window Interpolation
```text
@(HostField(PRERF)27EHostFieldGATE27E)
  !!execT100 $. ls[n ∈ ℤ ∩ [Y,Y^(3/2)], x ∈ [Y,Y^(3/2)]] $. @@(lem:lipschitz.4) laoo* $. /Y>=3, /0<ε<1/52, /e_D,e_L>=0
  =sub$. β_0 := 1/2 + (e_D + e_L + 83/16)*ε.
  HYP: K_0 >= 0 ∧ (∀ integer n ∈ [Y, Y^(3/2)], G(n) <= K_0 * n^(β_0)).
  PROOF:
    Since Y >= 3, Y^(3/2) - Y >= 3*(√3 - 1) > 2, so every x ∈ [Y, Y^(3/2)] lies within distance 1
    of some integer n ∈ [Y, Y^(3/2)]. By N25 Part 3 (|G(x) - G(n)| <= C_d) and x+1 <= 2*x, x^(β_0) >= 1:
    G(x) <= G(n) + C_d <= K_0*(x+1)^(β_0) + C_d <= (2^(β_0)*K_0 + C_d) * x^(β_0).
@(EHostField(GATE)27E)
  If Y^(29*ε/16) >= 2^(β_0)*K_0 + C_d Then:
    ∀ x ∈ [Y, Y^(3/2)], G(x) <= x^(1/2 + (e_D + e_L + 7)*ε).
```
* **Vector:** `[Implication, RealAlg, DiffLipschitz, 27, CLOSED_INTERNAL, {N16, N25} -> {N39, N99}]`

### Node `N28` — Trivial-Level Row Weight & Non-Circular Witness Bridge (`eq:arithmetic-witness-bridge`)
```text
@(HostField(RF)28E)
  !!execT100 $. ms[F_{q,d}, S_{F_{q,d}}, R(x), T_q, T_d, T_qd] $. @@(eq:arithmetic-witness-bridge) laoo*
  =sub$.
    Γ := ℰ_0 × H  (abelian Artin quotient, ℰ_0 = (ℤ/2ℤ)^2, |H| = N_H),
    ξ_A(p^j) := (1/|I_p|) * ∑_{τ ∈ I_p} ξ(j*Fr_p + τ) = ξ^*(p^j)  (j >= 1),
    F_{q,d}(g) := 2 * 1_{χ_q(g)=1, χ_d(g)=-1} = (1 + χ_q(g) - χ_d(g) - (χ_q*χ_d)(g)) / 2,
    S_{F_{q,d}}(x) := ∑_p ∑_{j>=1} (log p) * ((2/|I_p|) ∑_{τ∈I_p} F_{q,d}(j*Fr_p + τ)) * (x/p^j - 1)_+ >= 0,
    R(x) := S_{F_{q,d}}(x) - x*log(x) + (1 + γ_E + c_{χ_q} - c_{χ_d} - c_{χ_q*χ_d})*x,
    (T_q, T_d, T_qd) := (g_{χ_q}, g_{χ_d}, g_{χ_q*χ_d}).
  EXACT IDENTITY (`eq:arithmetic-witness-bridge`):
    G(x) = R(x) - T_q(x) + T_d(x) + T_qd(x)
  PROOF: Direct substitution of the coset-average identity for F_{q,d} into S_{F_{q,d}} and definition of g_χ.
  SOCKET_INSTANTIATION: Instantiates the abstract bridge hypothesis of Prop. 2.2(4) via N28 ↦ N15.
```
* **Vector:** `[Equality, GaloisAlg, Orthogonality, 28, CLOSED_INTERNAL, {N22, N24} -> {N29, N39} (↦ N15)]`

### Node `N29` — Proposition 3.3(1) (`prop:centering-lower-bound`): Exact Finite-Sum Centering
```text
@(HostField(RF)29E)
  !!execT100 $. ms[𝒜, ℳ, ℛ] $. @@(prop:centering-lower-bound.1) laoo* $. /N >= max_{g∈Σ_row}(A/w_g)
  =sub$.
    ψ_ch : ℰ_0 -> {±1} order-2 character (trivial on H), ψ_ch(g_0) = -1,
    Φ := ker(ψ_ch),  Σ_row := Γ \ Φ,  |Φ| = |Σ_row| = 2*N_H,
    A > 0,  w : Φ -> (0, ∞),  bijection π : Σ_row -> Φ,  w_g := w(π(g)),
    𝒜(N,A,w,π) := (1/|Φ|) ∑_{g∈Σ_row} ∑_{ξ∈Γ^} conj(ξ(g)) ∑_{n<=N} Λ(n) ξ^*(n) (A/n - w_g)_+,
    ℳ(A,w)     := A*log(A) - (1+γ_E)*A - (A/|Φ|) ∑_{ρ∈Φ} log(w(ρ)) + A*c_{ψ_ch^*},
    ℛ(A,w,π)   := (1/|Φ|) ∑_{g∈Σ_row} ∑_{ξ∈Γ^} conj(ξ(g)) * w_g * g_{ξ^*}(A/w_g).
  EXACT IDENTITY:
    𝒜(N, A, w, π) - ℳ(A, w) = ℛ(A, w, π).
  PROOF:
    Since N >= A/w_g, truncation at n <= N equals full ramp sum:
      ∑_{n<=N} Λ(n) ξ^*(n) (A/n - w_g)_+ = w_g*g_{ξ^*}(A/w_g) + [A*log A - A*log w_g - (1+γ_E)*A if ξ=1 | -A*c_{ξ^*} if ξ≠1].
    Bijection π maps ∑_{g∈Σ_row} log w_g -> ∑_{ρ∈Φ} log w(ρ).
    Orthogonality for ξ ≠ 1: ∑_{g∈Σ_row} conj(ξ(g)) = -∑_{g∈Φ} conj(ξ(g)) = -|Φ| if ξ = ψ_ch, else 0.
    Multiplying by -A*c_{ξ^*}/|Φ| yields +A*c_{ψ_ch^*} => 𝒜 - ℳ = ℛ.
```
* **Vector:** `[Equality, GaloisAlg, Orthogonality, 29, CLOSED_INTERNAL, {N24, N28} -> {N31, N39}]`

### Node `N30` — Proposition 3.3(2): Single-Character & Annihilator Lower Bound
```text
@(HostField(PRERF)30EHostFieldGATE30E)
  !!execT100 $. ms[ξ|_{H_0}=1] $. @@(prop:centering-lower-bound.2) laoo* $. /x>=3, /ε>0, /|y_t-x|<=1
  =sub$.
    H_0 <= H (index o),  𝒯 ⊆ H (|𝒯| = h >= 1),  e_1(t) := g_0 + (0, t),
    Ann(H_0) := {ξ ∈ Γ^ : ξ|_{H_0} = 1}  (|Ann(H_0)| = M_ann = 4*o),
    Partition Ann(H_0) = Retained ⊔ Outside:
      Retained: 1 ∈ Retained ∧ w_1 = 1, ξ(g_0) = 1, w_ξ ∈ ℝ,
                |(1/h)∑_{t∈𝒯} ξ(e_1(t)) - w_ξ| <= M_ann * x^(-1+ε), |c_{ξ^*}| <= K_0 (ξ≠1)
      Outside : |c_{ξ^*}| <= C_E * log(x)
    v_ξ(x) := [w_ξ * Re g_{ξ^*}(x) if Retained | -|g_{ξ^*}(x)| if Outside],
    A_1 := 5 + C_d + K_0 + M_ann*(4 + C_d + K_0) + 4*C_E.
  PROOF (3 exhaustive cases using N25 Part 3, y_t >= 2, max(y_t,x) <= x+1, log x <= 4*x^(1/4), log(x+1) <= 5*x^(1/4)):
    Case ξ = 1 (retained, w_1 = 1): avg >= G(x) - C_d.
    Case ξ ≠ 1 retained:
      |(1/h)∑ ξ(e_1(t)) (g(y_t)-g(x))| <= log(x+1) + C_d + K_0;
      g(1) = c_{ξ^*} => |g(x)| <= (x-1)*(log x + C_d + K_0) + K_0 <= x*(log x + C_d + K_0)
      => |(avg(ξ) - w_ξ)*g(x)| <= M_ann * x^ε * (log x + C_d + K_0).
    Case ξ outside: |ξ(e_1(t))| = 1 => avg >= -|g_{ξ^*}(x)| - log(x+1) - C_d - C_E*log(x).
    All 3 errors <= A_1 * x^(1/4 + ε)  =>  (1/h)∑_{t∈𝒯} Re(ξ(e_1(t)) g_{ξ^*}(y_t)) >= v_ξ(x) - A_1*x^(1/4+ε).
@(EHostField(GATE)30E)
  If x^(1/4) >= M_ann * A_1 Then:   (* summing over all M_ann characters *)
    (1/h) ∑_{t∈𝒯} Re ∑_{ξ|_{H_0}=1} ξ(e_1(t)) g_{ξ^*}(y_t)
      >= ∑_{ξ retained} w_ξ Re g_{ξ^*}(x) - ∑_{ξ outside} |g_{ξ^*}(x)| - x^(1/2 + ε).
```
* **Vector:** `[Bound, AnalyticNT, DiffLipschitz, 30, CLOSED_INTERNAL, {N25} -> {N39, N99}]`

### Node `N31` — Remark 3.4 (`rem:thin-cutoff`): Thin-Place Truncation Constraint
```text
@(HostField(REM)31E)
  $.rem0 $.domain[/|A/b - x| <= 1, /0 < w <= 2*b', /b'*X' <= x*b, /X' = exp(x^(ε/3))]
  CONSTRAINT:
    A/w >= ((x - 1)*b) / (2*b') >= ((x - 1)/(2*x)) * X' = ((x - 1)/(2*x)) * exp(x^(ε/3))
    => Any common finite-sum cutoff N in N29 must satisfy N >= ((x - 1)/(2*x)) * exp(x^(ε/3)).
```
* **Vector:** `[Bound, RealAlg, Direct, 31, CLOSED_INTERNAL, {N29} -> {N37, N39}]`

## 3.3 Trivial-Level Independent Selection of Centered Twists (`sec:twist-selection`, Theorem 3.5)

### Node `N33` — Character Decomposition of `Gal(E_0/ℚ)`
```text
@(HostField(DEF)33E)
  $.char0 $.domain[/e_x >= 1]
  =sub$.
    χ_8 := unique nontrivial real character of K = ℚ(ζ_(2^(e_x+2)))^+ (conductor 8),
    RealChars(E_0)   := {1, χ_8} × {1, χ_q, χ_d, χ_q*χ_d}  (8 total),
    MovingReal(E_0)  := {1, χ_8} × {χ_q, χ_d, χ_q*χ_d}     (6 moving characters),
    HostChars(E_0)   := {1} ⊔ {χ_8} ⊔ MovingReal(E_0) ⊔ NonReal(E_0),
    conductor_bound  := ∀ ξ^* ∈ HostChars(E_0), f(ξ^*) | 2^(e_x+2) * q * d.
```
* **Vector:** `[Def, GaloisAlg, Direct, 33, CLOSED_INTERNAL, {N22} -> {N35, N36, N37, N38}]`

### Node `N34` — Theorem 3.5, Step 1: Weighted Pair Count (`eq:pair-count`)
```text
@(HostField(STEP)34E)
  !!execT200 $. ms[𝒫(Y), 𝒬, 𝒟(q)] $. @@(eq:pair-count) laoo** $. /Y_large, /κ_S > 0
  SOCKETS: [[E:EXT1_PNT_AP]], [[E:EXT3_ThornerZaman]], [[E:EXT4_Siegel]], [[E:EXT5_BrunTitchmarsh]]
  =sub$.
    P_0  := 16 * ∏_{2 < p <= A_Y} p <= Q_aux^C  (absolute C > 0),
    𝒬    := {q prime : q ≡ 3 (mod 8), Q_aux^(1/2) < q <= Q_aux},
    𝒟(q) := {d prime ∈ (D_aux^(1/2), D_aux] : (q, d) ∈ 𝒫(Y)}.
  DERIVATION:
    1. PNT + Mertens in 3 (mod 8): |𝒬| = Q_aux^(1 - o(1)), ∑_{q∈𝒬} 1/(q-1) -> (log 2)/4.
    2. gcd(q, P_0) = 1 => φ(q*P_0) = (q - 1)*φ(P_0), q*P_0 <= Q_aux^(C+1).
    3. Lower bound: [[E:EXT3_ThornerZaman]] on (D_aux/2, D_aux] + [[E:EXT4_Siegel]]:
       |𝒟(q)| >>_{κ_S} Q_aux^(-κ_S) * D_aux / ((q - 1) * φ(P_0) * log D_aux).
    4. Upper bound: [[E:EXT5_BrunTitchmarsh]] on (0, D_aux]:
       |𝒟(q)| << D_aux / ((q - 1) * φ(P_0) * log D_aux).
    5. Sum over q ∈ 𝒬:
       |𝒫(Y)| >>_{κ_S} Q_aux^(-κ_S) * D_aux / (φ(P_0) * log D_aux).
```
* **Vector:** `[Bound, AnalyticNT, Sieve, 34, CLOSED_MOD_EXT(EXT1,EXT3,EXT4,EXT5), {N20, N21, EXT1, EXT3, EXT4, EXT5} -> {N35, N38}]`

### Node `N35` — Theorem 3.5, Step 2: Zero-Free Rectangles via Heath-Brown Theorem 3
```text
@(HostField(PRERF)35EHostFieldSTEP35E)
  !!execT200 $. ms[MovingReal(E_0)] $. @@(thm:twist-selection.step2) laoo** $. /0<ε<1/52
  SOCKETS: [[E:EXT6_HeathBrownThm3]]
  =sub$.
    σ_0  := 1/2 + ε/2,
    T_HB := Q_aux^(ε/10),
    δ_HB := 2*ε / (3 - ε),
    b_0  := (4 - 2*ε) / (3 - ε) < 4/3.
  EXTERNAL_INPUT ([[E:EXT6_HeathBrownThm3]]):
    #{real primitive χ, cond <= R, zero in Re s >= σ_0, |Im s| <= T_HB}
      <<_ν (R*T_HB)^ν * R^(1 - δ_HB) * T_HB^(b_0)   (∀ ν > 0).

@(EHostField(STEP)35E)  (* Exception Exclusion: Bad_q and Bad_d/qd -> 𝒫_good(Y) *)
  {} $. proj()-- $. subX$.
  BRANCH_Q (χ_q, χ_8*χ_q):
    Dyadic intervals (U/2, U] ⊆ (Q_aux^(1/2), Q_aux], R = 8*U, T_HB <= U^(ε/5), ν = ε/32:
    EXACT_ARITH [CLOSED_INTERNAL]:
      δ_HB - b_0*ε/5 - ν*(1 + ε/5) > (2/3 - 4/15 - 261/8320)*ε > ε/3.
    => <= O_ε(U^(1 - ε/3)) bad q ∈ (U/2, U]; reciprocal weight <= O_ε(Q_aux^(-ε/6) * log Q_aux).
    Choose κ_S = ε/40 in N34:
      EXACT_ARITH [CLOSED_INTERNAL]: ε/40 - ε/6 = -17*ε/120 < 0
      => Fraction of pairs lost from bad q: O_ε(Q_aux^(ε/40 - ε/6) * log Q_aux) = o_ε(1).

  BRANCH_D (χ_d, χ_8*χ_d, χ_q*χ_d, χ_8*χ_q*χ_d):
    R = 8*Q_aux*D_aux; Q_aux, T_HB = D_aux^(o(1)); ν = ε/10:
    EXACT_ARITH [CLOSED_INTERNAL]: δ_HB > 2*ε/3 => δ_HB - ν > 17*ε/30 > ε/2.
    => <= O_ε(D_aux^(1 - ε/2)) bad characters.
    Each bad d-character kills <= Q_aux pairs; each bad qd-character determines {q,d} uniquely (q < d).
    => <= O_ε(Q_aux * D_aux^(1 - ε/2)) = o_ε(|𝒫(Y)|) pairs lost.

  OUTPUT:
    ns{𝒫_good(Y)} := 𝒫(Y) \ (Bad_q ∪ Bad_d)
    |𝒫_good(Y)| = (1 - o_ε(1)) * |𝒫(Y)|
    ∀ (q,d) ∈ 𝒫_good(Y), ∀ χ ∈ MovingReal(E_0): L(s, χ) ≠ 0 on {Re s >= σ_0, |Im s| <= T_HB}.
```
* **Vector:** `[Implication, AnalyticNT, ZeroDensity, 35, CLOSED_MOD_EXT(EXT6), {N33, N34, EXT6} ⇒ {N36, N37, N38}]`

### Node `N36` — Theorem 3.5, Step 3: Centered Bounds `|g_χ(x)|` and `|c_χ|` on the Rectangle
```text
@(HostField(STEP)36E)
  !!execT200 $. ms[g_χ(x), c_χ] $. @@(thm:twist-selection.step3) laoo** $. /(q,d)∈𝒫_good(Y), /x∈[Y,Y^(3/2)]
  SOCKETS: [[E:EXT7_HadamardMellin]]
  =sub$. σ_1 := 1/2 + 3*ε/5,  f := cond(χ).
  PROOF:
    1. Mellin inversion (z >= 1): S_χ(z) = (1/(2πi)) ∫_{2-i∞}^{2+i∞} (-L'/L(s,χ)) * z^s/(s*(s-1)) ds.
    2. Truncate at ±T_HB/2, shift to Re s = σ_1. Simple pole at s = 1 has residue -z*c_χ,
       canceling identically in g_χ(z) = S_χ(z) + z*c_χ.
    3. Clearance check [CLOSED_INTERNAL]: σ_1 - σ_0 = ε/10 > 0.
       Zeros within unit height of shifted segments have |γ| <= T_HB/2 + 1 <= T_HB => β < σ_0 = σ_1 - ε/10.
       By [[E:EXT7_HadamardMellin]] (Davenport Ch. 12): |L'/L(s,χ)| <<_ε log(f*(T_HB+3)) on shifted segments.
    4. Vertical integral ∫ |((σ_1+it)(σ_1-1+it))^(-1)| dt = O(1); horizontal + truncation = O_ε(z^2*log(f*(T_HB+3))/T_HB):
       |g_χ(z)| <<_ε z^(σ_1) * log(f*(T_HB+3)) + z^2 * log(f*(T_HB+3)) / T_HB.
    5. Bound on g_χ(x) (z = x ∈ [Y, Y^(3/2)]):
       log(f*(T_HB+3)) <<_ε Y^(ε/5)*(1 + log^2 Y),  T_HB = exp((ε/10)*Y^(ε/5)),
       EXACT_ARITH [CLOSED_INTERNAL]: σ_1 + ε/5 = 1/2 + 4*ε/5 < 1/2 + ε
       => |g_χ(x)| = O_ε(x^(1/2 + 4*ε/5)*(1 + log^2 x)) = o_ε(x^(1/2+ε)) <= x^(1/2+ε) for large Y.
    6. Bound on |c_χ| (evaluate at test scale z = (log f)^4):
       log T_HB = O_ε(log f); EXACT_ARITH [CLOSED_INTERNAL]: -1 + 12*ε/5 < 0 (since ε < 1/52)
       => |g_χ(z)|/z = O_ε(1).
       By N25 Part 1: |S_χ(z)|/z <= log z + O(1).
       By triangle inequality from g_χ(z) = S_χ(z) + z*c_χ:
       |c_χ| <= |g_χ(z)|/z + |S_χ(z)|/z <<_ε log(log f) <<_ε log x  =>  |c_χ| <= C_L * log x.
```
* **Vector:** `[Bound, ComplexAnalysis, ContourShift, 36, CLOSED_MOD_EXT(EXT7), {N24, N25, N33, N35, EXT7} -> {N38}]`

### Node `N37` — Theorem 3.5, Step 4: Thin-Scale Bounds for All Characters of `E_0`
```text
@(HostField(STEP)37E)
  !!execT200 $. ms[HostChars(E_0)] $. @@(thm:twist-selection.step4) laoo** $. /v >= (1/3)*exp(x^(ε/3))
  SOCKETS: [[E:EXT8_ClassicalZFR]], [[E:EXT7_HadamardMellin]]
  UNIFORM_ZFR (Exhaustive case split over N33 HostChars(E_0)):
    - NonReal(E_0)   : no exceptional zero by [[E:EXT8_ClassicalZFR]] (Iwaniec–Kowalski Thm. 5.26).
    - Principal (1)  : only pole at s = 1, classical ZFR holds.
    - Fixed χ_8      : fixed conductor 8, no zero near 1 after shrinking absolute constant.
    - MovingReal(E_0): zero-free on Re s >= σ_0, |Im s| <= T_HB by N35 (excludes real zeros near 1).
    => ∃ absolute c_1 > 0: ∀ ξ^* ∈ HostChars(E_0) (conductor f <= 2^(e_x+2)*q*d),
       L(s, ξ^*) ≠ 0 on Re s >= 1 - c_1 / log(f*(|t| + 3)).
  CONTOUR_SHIFT (L := log v, H_v := exp(√L), c_0 := c_1/2, σ_2 := 1 - c_0 / log(f*(H_v + 3))):
    Start at Re s = 1 + 1/L, truncate at ±H_v, shift to Re s = σ_2.
    Pole at s = 1 (double pole if ξ^* = 1) cancels identically in g_{ξ^*}(v).
    Local partial-fraction bound ([[E:EXT7_HadamardMellin]]): |L'/L(s,ξ^*)| << log^2(f*(H_v+3));
    kernel integral << log(3*f) + L => ∃ absolute b_2 > 0:
      |g_{ξ^*}(v)| << v * (log(3*f) + L)^3 * exp(-b_2 * min(√L, L / log(3*f))).
  EXPONENT_DOMINANCE:
    For x ∈ [Y, Y^(3/2)]: log(3*f) <<_ε x^(ε/5)*(1 + log^2 x) <<_ε L^(3/5)*(1 + log^2 L)
    => L / log(3*f) >>_ε x^(2*ε/15)/(1 + log^2 x) and √L >> x^(ε/6) (dominating log L uniformly).
    EXACT_ARITH [CLOSED_INTERNAL]: 1/3 - 1/5 = 2/15, min(1/6, 2/15) = 2/15 > 1/8.
    => Shrinking constant gives c = c(ε) > 0: |g_{ξ^*}(v)| <= v * exp(-c * x^(ε/8)).
```
* **Vector:** `[Bound, ComplexAnalysis, ZeroFreeRegion, 37, CLOSED_MOD_EXT(EXT7,EXT8), {N31, N33, N35, EXT7, EXT8} -> {N38}]`

### Node `N38` — Theorem 3.5 (`thm:twist-selection`): Convergence Output Node
```text
@(HostField(RF)38E)
  !!execT300 $. ns{𝒫_good(Y)} $. @@(thm:twist-selection) laoo*** $. /0<ε<1/52, /Y_large
  CONVERGENCE_OF(N34, N35, N36, N37):
    ∃ 𝒫_good(Y) ⊆ 𝒫(Y) with |𝒫_good(Y)| = (1 - o_ε(1))*|𝒫(Y)|, ∃ c(ε) > 0, C_L(ε) > 0:
    ∀ sufficiently large Y, ∀ (q,d) ∈ 𝒫_good(Y), ∀ x ∈ [Y, Y^(3/2)]:
      (1) ∀ χ ∈ MovingReal(E_0): |g_χ(x)| <= x^(1/2+ε) ∧ |c_χ| <= C_L * log(x),
      (2) ∀ ξ^* ∈ HostChars(E_0), ∀ v >= (1/3)*exp(x^(ε/3)): |g_{ξ^*}(v)| <= v * exp(-c * x^(ε/8)).
  LEAN_VERIFICATION_LINK: Formally checked in Theorem35.lean (zero sorry, core axioms only).
```
* **Vector:** `[Existential, AnalyticNT, Direct, 38, CLOSED_MOD_EXT(EXT1,EXT3,EXT4,EXT5,EXT6,EXT7,EXT8), {N33, N34, N35, N36, N37} -> {N39}]`

### Node `N39` — Section 3 Closure Node
```text
@(HostField(RF)39E)
  ns{HostSectionClosed} := {N21, N22, N23, N25, N27, N28, N29, N30, N31, N38}.
```
* **Vector:** `[Audit, AnalyticNT, ClosureCheck, 39, CLOSED_MOD_EXT(EXT1,EXT2,EXT3,EXT4,EXT5,EXT6,EXT7,EXT8), {N21, N22, N23, N25, N27, N28, N29, N30, N31, N38} -> {N99}]`

---

# PART 4: SECTION 4 — MELLIN TRANSFORMS OF UNFILTERED & FIXED-PRIME WITNESSES (`sec:full-mellin`)

## 4.1 The Unfiltered Witness `G`

### Node `N40` — Unfiltered Witness & Mellin Transform Definition
```text
@(MellinWit(DEF)40E)
  $.mellin0 =sub$.
    G(y) := ∑_{n<=y} Λ(n)*(y/n - 1) - y*log(y) + (1 + γ_E)*y   (y >= 1),
    F(z) := M[G](z) := ∫_1^∞ G(y) * y^(-z-1) dy                 (Re z > 1).
```
* **Vector:** `[Def, MellinLaplace, Direct, 40, CLOSED_INTERNAL, {N00, N02} -> {N41}]`

### Node `N41` — Proposition 4.1 (`prop:mellin-G`): Mellin Identity & Pole Structure of `F`
```text
@(MellinWit(RF)41E)
  !!execT200 $. ms[F(z)] $. @@(eq:full-mellin) laoo** $. /Re z > 1 -> ℂ
  SOCKETS: [[E:EXT0_ClassicalZetaL]]
  SINGLE_TERM_KERNEL:
    ∀ n >= 1, Re z > 1: ∫_1^∞ (y/n - 1)_+ * y^(-z-1) dy = n^(-z)/(z-1) - n^(-z)/z = n^(-z)/(z*(z-1)).
  FUBINI_JUSTIFICATION:
    With σ = Re z > 1, ∑_{n>=1} Λ(n) * n^(-σ)/(σ*(σ-1)) < ∞.
  EXACT IDENTITY (`eq:full-mellin`):
    F(z) = -ζ'(z)/(z*(z-1)*ζ(z)) - 1/(z-1)^2 + (1 + γ_E)/(z-1).
  MEROMORPHIC PROPERTIES ON ℂ (using [[E:EXT0_ClassicalZetaL]] for meromorphic continuation & Laurent expansion of ζ):
    (1) Removable singularity at z = 1:
        ζ(z) = (z-1)^(-1) + γ_E + O(z-1) => ζ'(z)/ζ(z) = -(z-1)^(-1) + γ_E + O(z-1)
        => -ζ'(z)/(z*(z-1)*ζ(z)) = 1/(z-1)^2 - (1+γ_E)/(z-1) + O(1), canceling singular terms identically.
    (2) Conjugate symmetry: G(y) ∈ ℝ on Re z > 1 + analytic continuation => F(conj z) = conj(F(z)).
    (3) Poles in Re z > 0 (`eq:witness-residue`): precisely the zeros ρ of ζ in Re z > 0 (ρ ≠ 0, 1);
        every pole is simple with nonzero residue Res_{z=ρ} F(z) = -m_ρ(ζ) / (ρ*(ρ - 1)) ≠ 0.
    (4) No real poles in Re z > 0: ζ(z) > 0 for real z > 1;
        (1 - 2^(1-z))*ζ(z) = ∑_{n>=1} (-1)^(n-1)*n^(-z) > 0 for real z ∈ (0, 1).
```
* **Vector:** `[Equality, MellinLaplace, FubiniLaurent, 41, CLOSED_MOD_EXT(EXT0), {N40, EXT0} -> {N47, N61}]`

## 4.2 The Fixed-Prime Filtered Witness `G_d`

### Node `N43` — Fixed-Prime `Q_0`-Admissible Witness `R_d`, `G_d`, `c_d` (`eq:fixed-prime-remainder`, `eq:fixed-prime-witness`, `eq:cd-formula`)
```text
@(MellinWit(DEF)43E)
  $.mellin_d0 $.domain[/16 | Q_0 (e.g. Q_0 = 18480 = 16*3*5*7*11)]
  =sub$.
    Q_0-admissible prime d := (d prime) ∧ (d ≡ Q_0/2 - 1 (mod Q_0))
      => 8 | (Q_0/2) => d ≡ 7 (mod 8), gcd(d, Q_0) = 1,
         χ_d(n) := (n/d) = (-d/n) primitive odd quadratic character of conductor d, χ_d(2) = 1.
    R_d(y) := ∑_{1<=n<=y, n≡1 (mod Q_0)} Λ(n)*(1 - χ_d(n))*(1/n - 1/y) - (log y)/φ(Q_0) - c_d,
    G_d(y) := y * R_d(y) = ∑_{1<=n<=y, n≡1 (mod Q_0)} Λ(n)*(1 - χ_d(n))*(y/n - 1) - (y*log y)/φ(Q_0) - c_d*y,
    c_d    := (1/φ(Q_0)) * [ -(1 + γ_E) - ∑_{p|Q_0} (log p)/(p-1)
                             - ∑_{χ (mod Q_0), χ≠χ_0} L'(1,χ)/L(1,χ)
                             + ∑_{χ (mod Q_0)} L'(1, χ*χ_d)/L(1, χ*χ_d) ]  ∈ ℝ,
    F_d(z) := M[G_d](z) := ∫_1^∞ G_d(y) * y^(-z-1) dy   (Re z > 1).
```
* **Vector:** `[Def, MellinLaplace, Direct, 43, CLOSED_INTERNAL, {N02} -> {N44, N62, N69}]`

### Node `N44` — Proposition 4.2 (`prop:mellin-Gd`): Mellin Identity & Pole Structure of `F_d`
```text
@(MellinWit(RF)44E)
  !!execT200 $. ms[F_d(z)] $. @@(eq:mellin-Gd) laoo** $. /Q_0-admissible d
  SOCKETS: [[E:EXT0_ClassicalZetaL]]
  ORTHOGONALITY_IDENTITY (∀ n >= 1):
    1_{n≡1 (mod Q_0)} * (1 - χ_d(n)) = (1/φ(Q_0)) * ∑_{χ (mod Q_0)} (χ(n) - (χ*χ_d)(n)).
  EXACT IDENTITY (`eq:mellin-Gd`):
    F_d(z) = (1/(φ(Q_0)*z*(z-1))) * ∑_{χ (mod Q_0)} (-L'(z,χ)/L(z,χ) + L'(z,χ*χ_d)/L(z,χ*χ_d))
             - 1/(φ(Q_0)*(z-1)^2) - c_d/(z-1).
  MEROMORPHIC PROPERTIES ON ℂ (using [[E:EXT0_ClassicalZetaL]] for continuation & Re z >= 1 nonvanishing of L(z,ψ)):
    (1) Removable singularity at z = 1:
        L(z,χ_0) = ζ(z)*∏_{p|Q_0}(1 - p^(-z))
        => -L'(z,χ_0)/(z*(z-1)*L(z,χ_0)) = 1/(z-1)^2 + (-(1+γ_E) - ∑_{p|Q_0} (log p)/(p-1))/(z-1) + O(1).
        Every χ ≠ χ_0 and every χ*χ_d (since d ∤ Q_0, χ_d primitive mod d) is nonprincipal,
        holomorphic & nonvanishing at z = 1, contributing ∓ (L'(1,ψ)/L(1,ψ))/(z-1) + O(1).
        Summing & comparing with c_d (`eq:cd-formula`) cancels both singular terms identically.
    (2) Conjugate symmetry: G_d(y) ∈ ℝ => F_d(conj z) = conj(F_d(z)).
    (3) Simple poles in Re z > 0 (`eq:Gd-residue`):
        Imprimitive Euler factors ∏_{p|M}(1 - ψ^*(p)*p^(-z)) do not vanish on Re z > 0;
        Dirichlet L-functions do not vanish on Re z >= 1 ([[E:EXT0_ClassicalZetaL]]) => poles lie in 0 < Re z < 1, all simple:
        Res_{z=z_0} F_d(z) = -(1/(φ(Q_0)*z_0*(z_0-1))) * (∑_χ m_{z_0}(L(·,χ)) - ∑_χ m_{z_0}(L(·,χ*χ_d))).
    (4) Nonvanishing-twist open set Ω ⊆ {0 < Re z < 1}:
        If ∏_{χ (mod Q_0)} L(z, χ*χ_d) ≠ 0 on Ω Then:
          - Every zero ρ ∈ Ω of ζ has m_ρ(L(·,χ_0)) = m_ρ(ζ) >= 1 and all other m_ρ(L(·,χ)) >= 0
            => ρ is a simple pole of F_d with nonzero residue.
          - Every real pole β_0 ∈ Ω ∩ (0, 1) of F_d (if any) has strictly positive residue:
            Res_{z=β_0} F_d(z) = (∑_χ m_{β_0}(L(·,χ))) / (φ(Q_0)*β_0*(1 - β_0)) > 0.
```
* **Vector:** `[Equality, MellinLaplace, FubiniLaurent, 44, CLOSED_MOD_EXT(EXT0), {N43, EXT0} -> {N47, N69}]`

### Node `N47` — Section 4 Closure Node
```text
@(MellinWit(RF)47E)
  ns{MellinTransformsClosed} := {N41, N44}.
```
* **Vector:** `[Audit, MellinLaplace, ClosureCheck, 47, CLOSED_MOD_EXT(EXT0), {N41, N44} -> {N99}]`

---

# PART 5: SECTION 5 — LOCALIZED WINDOWED MELLIN POLE EXCLUSION BY POSITIVE POWER SUMS (`sec:power-sum-proof`)

### Node `N50` — Explicit Tail Constant `c_tail` (`eq:tail-c`)
```text
@(PowerSum(DEF)50E)
  $.tail0 =sub$.
    c_tail := min{ log(11/10) - 1/12,  log(9/10) + 3/26 }.
  POSITIVITY PROOF [CLOSED_INTERNAL]:
    log(11/10) = ∫_10^11 t^(-1) dt > 1/11 > 1/12  => log(11/10) - 1/12 > 0.
    -log(9/10) = ∫_9^10  t^(-1) dt < 1/9  < 3/26  => log(9/10) + 3/26  > 0.
    => c_tail > 0.
```
* **Vector:** `[Bound, ComplexAnalysis, Direct, 50, CLOSED_INTERNAL, {N00, N02} -> {N51, N52, N57}]`

### Node `N51` — Theorem 5.1 Setup & Step 1: Normalized Mellin Moments (`eq:window-premise`, `eq:sigma-parameter`, `eq:moment-definition`)
```text
@(PowerSum(DEF)51E)
  $.ps0 $.domain[/θ ∈ (1/2, 1), /f:[0,∞)->ℝ loc.int., /|f(s)| <= C_f*e^(2s) (C_f>0)]
  =sub$.
    F_f(z)     := ∫_0^∞ e^(-z*s) * f(s) ds                       (Re z > 2),
    I_θ(f; U)  := ∫_U^(3U/2) [e^(-θ*s) * f(s)]_+ ds,
    HYP_WINDOW := ∃ arbitrarily large U >= log 2: I_θ(f; U) <= 1 (`eq:window-premise`),
    σ          := real > 2 + (2 - θ)/(e^(c_tail) - 1)            (`eq:sigma-parameter`),
    Δ_0        := σ - θ,
    HYP_MEROM  := F_f continues meromorphically to D(σ, Δ_0) with:
                  (a) every pole in D(σ, Δ_0) is simple,
                  (b) every real pole in D(σ, Δ_0) (if any) has strictly positive residue.
  STEP_1 (Moments, `eq:moment-definition`):
    ∀ integer j >= 1,
    M_j := ((-1)^(j-1)/(j-1)!) * F_f^((j-1))(σ) = ∫_0^∞ (s^(j-1)/(j-1)!) * e^(-σ*s) * f(s) ds.
    (Differentiation under integral justified by dominated convergence using |f(s)| <= C_f*e^(2s) on Re z > 2.)
```
* **Vector:** `[Def, MellinLaplace, Direct, 51, CLOSED_INTERNAL, {N50} -> {N52, N53}]`

### Node `N52` — Theorem 5.1, Step 2: Window Localization & Upper Moment Bound (`eq:index-block`, `eq:moment-upper`)
```text
@(PowerSum(STEP)52E)
  !!execT200 $. ls[lower_tail, middle_window, upper_tail] $. @@(eq:moment-upper) laoo**
  =sub$. η_σ := σ - 2 > 0,  λ_* := η_σ / 10,  Block(U) := {j ∈ ℤ : (6/5)*η_σ*U <= j <= (13/10)*η_σ*U} (`eq:index-block`).
  PROOF (j >= 1 since η_σ*U > 0):
    1. Lower tail [0, U]: e^(-η_σ*s) <= e^(λ_* U) * e^(-(η_σ+λ_*)*s) and λ_* U <= j/12
       => ∫_0^U (s^(j-1)/(j-1)!) e^(-η_σ*s) ds <= e^(λ_* U) / (η_σ + λ_*)^j <= η_σ^(-j) * e^(-j*(log(11/10) - 1/12)).
    2. Upper tail [3U/2, ∞): e^(-η_σ*s) <= e^(-3*λ_* U/2) * e^(-(η_σ-λ_*)*s) and 3*λ_* U/2 >= 3*j/26
       => ∫_(3U/2)^∞ (s^(j-1)/(j-1)!) e^(-η_σ*s) ds <= e^(-3*λ_* U/2)/(η_σ - λ_*)^j <= η_σ^(-j) * e^(-j*(log(9/10) + 3/26)).
    3. Combining with |f(s)| <= C_f*e^(2s): |lower + upper tails| <= 2*C_f * (η_σ * e^(c_tail))^(-j).
    4. Middle window [U, 3U/2]: (Δ_0*s)^(j-1)/(j-1)! <= e^(Δ_0*s)
       => ∫_U^(3U/2) (s^(j-1)/(j-1)!) e^(-σ*s) f(s) ds <= Δ_0^(-(j-1)) * I_θ(f; U).
    5. Condition `eq:sigma-parameter` <=> η_σ * e^(c_tail) > Δ_0.
       With I_θ(f; U) <= 1 and C_0 := Δ_0 + 2*C_f:
       M_j <= C_0 / Δ_0^j   (∀ j ∈ Block(U)).
```
* **Vector:** `[Bound, MellinLaplace, Direct, 52, CLOSED_INTERNAL, {N50, N51} -> {N56}]`

### Node `N53` — Theorem 5.1, Step 3: Nearest Poles & Cauchy Estimate (`eq:pole-moments`)
```text
@(PowerSum(STEP)53E)
  !!execT200 $. subX$. [assume ∃ pole ρ ∈ D(σ, Δ_0)] $. @@(eq:pole-moments) laoo**
  PROOF:
    Compact disk cl(D(σ, |σ - ρ|)) ⊂ D(σ, Δ_0) contains finitely many poles, all at positive distance from σ
    (since F_f is holomorphic on Re z > 2 ∋ σ).
    Let d_pole ∈ (0, Δ_0) be minimum distance from σ to a pole in D(σ, Δ_0);
    let ρ_1, ..., ρ_N be the distinct nearest poles (|σ - ρ_ν| = d_pole).
    By discreteness, choose r ∈ (d_pole, Δ_0) with no other poles in cl(D(σ, r)).
    By hypothesis (a), each ρ_ν is simple with nonzero residue 𝔯_ν := Res_{z=ρ_ν} F_f(z):
      F_f(z) = ∑_{ν=1}^N 𝔯_ν / (z - ρ_ν) + F_reg(z)   (F_reg holomorphic on neighborhood of cl(D(σ, r))).
    Differentiating (j-1) times at σ and applying Cauchy's inequality on |z - σ| = r:
      M_j = ∑_{ν=1}^N 𝔯_ν / (σ - ρ_ν)^j + ℛ_j,   |ℛ_j| <= C_1 / r^j,
      C_1 := r * max_{|z-σ|=r} |F_reg(z)|  (independent of j and U).
```
* **Vector:** `[Equality, ComplexAnalysis, ContourShift, 53, CLOSED_INTERNAL, {N51} -> {N54}]`

### Node `N54` — Theorem 5.1, Step 4: Positive Power Sum in Every Sufficiently Long Block (`eq:moment-lower`)
```text
@(PowerSum(STEP)54E)
  !!execT200 $. ms[Σ_j] $. @@(eq:moment-lower) laoo**
  =sub$.
    ω_ν := d_pole / (σ - ρ_ν)   (distinct unit-modulus complex numbers),
    Σ_j := ∑_{ν=1}^N 𝔯_ν * ω_ν^j ∈ ℝ  (since f real => F_f(conj z) = conj F_f(z) => conjugate-paired poles/residues).
  LEMMA_GEOM: ∀ |ω| = 1, ω ≠ 1: |(1/L_blk) ∑_{j=j_0}^{j_0+L_blk-1} ω^j| <= 2 / (L_blk * |1 - ω|) -> 0 uniformly in j_0.
  EXHAUSTIVE CASE SPLIT:
    CASE_4a (one nearest pole is real):
      Unique ν_0 with ω_{ν_0} = 1 (ρ_{ν_0} = σ - d_pole; σ + d_pole > 2 is holomorphic so ω_ν = -1 impossible).
      By hypothesis (b), 𝔯_{ν_0} > 0. All other ω_ν ≠ 1
      => block mean of Σ_j -> 𝔯_{ν_0} > 0 uniformly in j_0.
      Set c_ρ := 𝔯_{ν_0}/2 > 0 => every sufficiently long block has ∃ j with Σ_j >= c_ρ.
    CASE_4b (no nearest pole is real):
      Every ω_ν ≠ 1 and ω_ν * conj(ω_{ν'}) ≠ 1 (ν ≠ ν')
      => uniformly in j_0 as L_blk -> ∞:
         mean(Σ_j) -> 0,   mean(|Σ_j|^2) -> V := ∑_{ν=1}^N |𝔯_ν|^2 > 0.
      Put 𝔅_* := ∑_{ν=1}^N |𝔯_ν| > 0; |Σ_j|^2 <= 𝔅_* * |Σ_j|
      => for large L_blk, mean(|Σ_j|) >= V/(2*𝔅_*) and |mean(Σ_j)| <= V/(4*𝔅_*).
      Since Σ_j ∈ ℝ: mean([Σ_j]_+) = (1/2)*(mean(|Σ_j|) + mean(Σ_j)) >= V/(8*𝔅_*) =: c_ρ > 0
      => every sufficiently long block has ∃ j with Σ_j >= c_ρ.
  LOWER_MOMENT_BOUND (`eq:moment-lower`):
    For any such j, ℛ_j = M_j - d_pole^(-j)*Σ_j ∈ ℝ => M_j >= c_ρ / d_pole^j - C_1 / r^j.
```
* **Vector:** `[Existential, HarmonicPowerSum, PositivePowerSum, 54, CLOSED_INTERNAL, {N53} -> {N56}]`

### Node `N56` — Theorem 5.1, Step 5: Contradiction Closure (`eq:strict-power-sum`, `thm:window-exclusion`)
```text
@(PowerSum(RF)56E)
  !!execT300 $. ns{D(σ, Δ_0)} $. @@(thm:window-exclusion) laoo***
  PROOF:
    Since 0 < d_pole < Δ_0 and d_pole < r, ∃ J_0 >= 1 such that ∀ integer j >= J_0 (`eq:strict-power-sum`):
      C_0*(d_pole/Δ_0)^j + C_1*(d_pole/r)^j < c_ρ   <=>   C_0/Δ_0^j < c_ρ/d_pole^j - C_1/r^j.
    As U -> ∞, block width (1/10)*η_σ*U -> ∞ and lower endpoint (6/5)*η_σ*U -> ∞.
    By HYP_WINDOW (`eq:window-premise`), pick U large enough that I_θ(f; U) <= 1, (6/5)*η_σ*U >= J_0,
    and N54 produces j ∈ Block(U) with Σ_j >= c_ρ.
    Then j >= J_0, so N52 ⊣ N54:
      C_0 / Δ_0^j >= M_j >= c_ρ / d_pole^j - C_1 / r^j > C_0 / Δ_0^j.   CONTRADICTION.
  CONCLUSION: F_f is holomorphic on D(σ, Δ_0).
```
* **Vector:** `[Nonexistence, ComplexAnalysis, Contradiction, 56, CLOSED_INTERNAL, {N52, N54} -> {N57, N61, N69}]`

### Node `N57` — Section 5 Closure Node
```text
@(PowerSum(RF)57E)
  ns{WindowExclusionClosed} := {N50, N51, N52, N53, N54, N56}  (* 100% self-contained & unconditional *).
```
* **Vector:** `[Audit, ComplexAnalysis, ClosureCheck, 57, CLOSED_INTERNAL, {N50, N56} -> {N99}]`

---

# PART 6: SECTION 6 — COFINAL-WINDOW CRITERIA FOR THE RIEMANN HYPOTHESIS (`sec:critical-line-closure`)

## 6.1 The Unfiltered Cofinal-Window Criterion

### Node `N61` — Theorem 6.1 (`thm:rh-unfiltered`): Unfiltered Cofinal-Window RH Criterion
```text
@(RHCriteria(RF)61E)
  !!execT300 $. ns{zeros of ζ in 0 < Re s < 1} $. @@(thm:rh-unfiltered) laoo***
  SOCKETS: [[E:EXT0_ClassicalZetaL]]
  PREMISE_SOCKET:
    <<S:Cofinal_G>> := ∀ α ∈ (1/2, 1), ∀ Y_0 >= 2, ∃ Y >= Y_0: ∀ y ∈ [Y, Y^(3/2)], G(y) <= y^α (`eq:cofinal-G`).
  TARGET: ∀ nontrivial zero ρ of ζ, Re ρ = 1/2.
  PROOF:
    1. Assume for contradiction ζ(ρ) = 0 with β := Re ρ ∈ (1/2, 1).
    2. Choose α, θ with 1/2 < α < θ < β < 1; set κ := θ - α > 0.
    3. Choose σ > 2 + (2 - θ)/(e^(c_tail) - 1) large enough that
       (σ - θ)^2 - |σ - ρ|^2 = 2*σ*(β - θ) + θ^2 - β^2 - (Im ρ)^2 > 0  =>  ρ ∈ D(σ, Δ_0) (Δ_0 := σ - θ).
    4. Put f(s) := G(e^s) (s >= 0). Since 0 <= ∑_{n<=x} Λ(n)*(x/n - 1) <= x*log(x)*(1 + log x),
       ∃ absolute C_G > 0: |f(s)| <= C_G * e^(2s).
    5. For each window [Y, Y^(3/2)] from <<S:Cofinal_G>>, set U := log Y:
       f(s) <= e^(α*s) on [U, 3U/2] => I_θ(f; U) <= ∫_U^(3U/2) e^(-κ*s) ds <= e^(-κ*U)/κ -> 0 (U -> ∞)
       => I_θ(f; U) <= 1 for arbitrarily large U.
    6. By N41 (Prop. 4.1), F = F_f is meromorphic on D(σ, Δ_0), simple poles only, no real poles, pole at ρ ∈ D(σ, Δ_0).
    7. Contradicts N56 (Thm. 5.1) => every zero ρ in 0 < Re ρ < 1 satisfies Re ρ <= 1/2.
    8. Functional equation + conjugate symmetry of ζ ([[E:EXT0_ClassicalZetaL]], applied to 1 - conj ρ)
       => Re ρ >= 1/2 => Re ρ = 1/2.
```
* **Vector:** `[Implication, ComplexAnalysis, Contradiction, 61, CONDITIONAL(<<S:Cofinal_G>>, EXT0), {N02, N41, N56, EXT0, <<S:Cofinal_G>>} -> {N99}]`

## 6.2 Zero Avoidance and the Fixed-Prime Filtered Criterion

### Node `N62` — Lemma 6.2 (`lem:hb-unrestricted`): Quadratic Large Sieve on Unrestricted Integers
```text
@(RHCriteria(RF)62E)
  !!execT200 $. ms[𝒟_{Q_0}(X)] $. @@(lem:hb-unrestricted) laoo** $. /16|Q_0, /X>=4, /N>=1, /√N < X/2, /ν>0
  SOCKETS: [[E:EXT9_HeathBrownThm1]]
  =sub$. 𝒟_{Q_0}(X) := {Q_0-admissible primes d ∈ (X/2, X]},  (b_n)_{1<=n<=N} ⊂ ℂ.
  PROOF:
    1. Unique factorization: every n ∈ [1, N] writes uniquely as n = 2^r * k^2 * n_0 (r >= 0, k odd, n_0 odd sqfree).
    2. ∀ d ∈ 𝒟_{Q_0}(X): d ≡ 7 (mod 8) => χ_d(2) = 1; k <= √N < X/2 < d => χ_d(k)^2 = 1
       => χ_d(2^r * k^2 * n_0) = χ_d(n_0).
    3. Split by m = 2^r * k^2 <= N (k odd) and Cauchy–Schwarz with weights m^(-1/2):
       |∑_{n<=N} b_n χ_d(n)|^2 <= (∑_{2^r k^2 <= N} (2^r k^2)^(-1/2)) * ∑_{2^r k^2 <= N} (2^r k^2)^(1/2) * |∑_{n_0 <= N/m, odd sqfree} b_{m n_0} χ_d(n_0)|^2.
       Weight sum <= (∑_{r>=0} 2^(-r/2))*(∑_{k<=√N} k^(-1)) << log(2*N).
    4. Every d ∈ 𝒟_{Q_0}(X) is odd squarefree <= X; apply [[E:EXT9_HeathBrownThm1]] (Heath-Brown 1995 Thm. 1):
       MAIN_BOUND:
         ∑_{d∈𝒟_{Q_0}(X)} |∑_{n<=N} b_n χ_d(n)|^2
           <<_ν (X*N)^ν * (X + N) * log(2*N) * ∑_{2^r k^2 <= N} (2^r k^2)^(1/2) * ∑_{n_0 <= N/(2^r k^2), odd sqfree} |b_{2^r k^2 n_0}|^2.
  SPECIAL_CASES:
    (1) b_n supported on (N/2, N], |b_n| <= B_0:
        inner sum <= B_0^2 * N/m; ∑ m^(-1/2) << log(2*N)
        => <<_ν (X*N)^ν * (X + N) * (log(2*N))^2 * B_0^2 * N.
    (2) |b_n| <= n^(-1/2) on 1 <= n <= N:
        inner sum <= (1/m)*log(3*N); ∑ m^(-1/2) << log(2*N)
        => <<_ν (X*N)^ν * (X + N) * (log(3*N))^3.
```
* **Vector:** `[Bound, AnalyticNT, CauchySchwarz, 62, CLOSED_MOD_EXT(EXT9), {N43, EXT9} -> {N63, N64}]`

### Node `N63` — Lemma 6.3 (`lem:zero-avoidance`), Part A: Mollifier Split & Type I Count
```text
@(RHCriteria(STEP)63E)
  !!execT200 $. subX$. [ℬ(X) = Type I ∪ Type II] $. @@(lem:zero-avoidance.type1) laoo** $. /16|Q_0, /θ∈(1/2,1), /H>=1
  SOCKETS: [[E:EXT0_ClassicalZetaL]], [[E:EXT1_PNT_AP]]
  =sub$.
    Fix single χ (mod Q_0) induced by primitive χ^* of conductor q_χ | Q_0;
    ψ_d := χ^* * χ_d (primitive of conductor q_d = q_χ * d);
    ℛ := [θ, 1] × [-H, H];
    ℬ(X) := {d ∈ 𝒟_{Q_0}(X) : L(s_d, ψ_d) = 0 for some s_d = β_d + i*γ_d ∈ ℛ};
    ν := (1/24)*(2*θ - 1)^2 ∈ (0, 1/24),   Y := X,   M := X^(θ - 1/2),
    M_d(s) := ∑_{m<=M} μ(m)*ψ_d(m)*m^(-s),   a_n := ∑_{m|n, m<=M} μ(m) (a_1=1, a_n=0 for 1<n<=M, |a_n|<=τ(n)<<_ν n^ν).
  MELLIN_SHIFT:
    ∑_{n>=1} a_n*ψ_d(n)*n^(-s_d)*e^(-n/Y) = (1/(2πi)) ∫_{(2)} L(s_d+w, ψ_d)*M_d(s_d+w)*Γ(w)*Y^w dw.
    Shift Re w = 2 -> Re w = 1/2 - β_d ∈ [-1/2, 1/2 - θ] ⊂ (-1, 0):
    crosses only simple pole of Γ(w) at w = 0 with residue L(s_d, ψ_d)*M_d(s_d) = 0.
    For large X: e^(-1/Y) >= 3/4, ∑_{n > Y*(log X)^2} |a_n|*e^(-n/Y) <= 1/4
    => every d ∈ ℬ(X) satisfies Type I (|∑_{M < n <= Y*(log X)^2} a_n ψ_d(n) n^(-s_d) e^(-n/Y)| >= 1/4)
       OR Type II (|(1/(2πi)) ∫_{(1/2-β_d)} L(s_d+w,ψ_d) M_d(s_d+w) Γ(w) Y^w dw| >= 1/4).
  TYPE_I_COUNT:
    Cover (M, Y*(log X)^2] by K << log X dyadic blocks (N/2, N];
    S_N(z; d) := ∑_{N/2 < n <= N} a_n*χ^*(n)*e^(-n/Y)*n^(-z)*χ_d(n) (entire in z).
    Mean-value property on disk |z - s_d| <= δ_0 := (log X)^(-1) + Cauchy–Schwarz:
      |S_N(s_d; d)|^2 <= ((log X)^2/π) ∬_{ℛ^+} |S_N(σ+it; d)|^2 dt dσ   (Area(ℛ^+) = O_H(1)).
    √N <= √(2X)*log X < X/2; |coeff| <<_ν N^(-θ+ν) on ℛ^+.
    Apply N62 Part (1):
      ∑_{d∈𝒟_{Q_0}(X)} |S_N(s_d; d)|^2 <<_{H,ν} (log X)^4*(X*N)^ν*(X+N)*N^(1-2*θ+2*ν) <<_{H,ν} X^(1+4*ν)*M^(1-2*θ)*(log X)^8.
    Pigeonhole over K << log X blocks:
      N_I <<_{H,ν} (log X)^10 * X^(1+4*ν) * M^(1-2*θ) <<_{H,ν} X^(1 - (1/2)*(2*θ - 1)^2 + 5*ν).
```
* **Vector:** `[Bound, AnalyticNT, CauchySchwarz, 63, CLOSED_MOD_EXT(EXT0,EXT1,EXT9), {N62, EXT0, EXT1} -> {N64}]`

### Node `N64` — Lemma 6.3 (`lem:zero-avoidance`), Part B: Type II Count & Zero Avoidance Closure
```text
@(RHCriteria(RF)64E)
  !!execT200 $. ms[L(1/2+it, ψ_d)] $. @@(lem:zero-avoidance.type2) laoo**
  SOCKETS: [[E:EXT10_ApproxFE]], [[E:EXT1_PNT_AP]], [[E:EXT0_ClassicalZetaL]]
  TYPE_II_COUNT:
    Substitute s_d + w = 1/2 + it: Re w = 1/2 - β_d ∈ [-1/2, -(θ - 1/2)];
    Stirling: |Γ(w)| <<_θ e^(-(π/2)*|t - γ_d|) <<_{θ,H} e^(-|t|);
    |Y^w| <= Y^(1/2-θ); |M_d(1/2+it)| <= 2*M^(1/2);
    Convexity bound |L(1/2+it, ψ_d)| << (Q_0*X*(1+|t|))^(1/2) => tail |t| > (log X)^2 is o(1).
    Cauchy–Schwarz in t:
      1 <<_{θ,H} Y^(1-2*θ) * M * ∫_{-(log X)^2}^{(log X)^2} |L(1/2+it, ψ_d)|^2 * e^(-|t|) dt.
    Parity 𝔞 ∈ {0, 1} of ψ_d = χ^* * χ_d is independent of d (since d ≡ 7 mod 8).
    By [[E:EXT10_ApproxFE]] (Iwaniec–Kowalski Thm. 5.3 & Prop. 5.4, weight e^(u^2)):
      L(1/2+it, ψ_d) = ∑_{n>=1} (ψ_d(n)/n^(1/2+it))*V_t(n/√q_d) + ω_{ψ_d,t}*∑_{n>=1} (conj(ψ_d(n))/n^(1/2-it))*V_{-t}(n/√q_d),
      |ω_{ψ_d,t}| = 1, γ(s) = π^(-(s+𝔞)/2)*Γ((s+𝔞)/2) independent of d.
    Set N_1 := (Q_0*X)^(1/2)*(1+|t|)^(1/2)*X^ν; choose A = ceil(1/ν) + 2 => tail n > N_1 is O_{Q_0,ν}(X^(-1/2)) = o(1).
    Insert Mellin integral for V_{±t} on η_1 := (log X)^(-1): |q_d^(u/2)| = O_{Q_0}(1), u-integral << log X.
    Since N_1 < X (and √N_1 < X/2), Cauchy–Schwarz in u + N62 Part (2):
      ∑_{d∈𝒟_{Q_0}(X)} |L(1/2+it, ψ_d)|^2 <<_{Q_0,ν} (log X)^5 * (X*N_1)^ν * (X + N_1) <<_{Q_0,ν} X^(1+3*ν)
      (uniformly for |t| <= (log X)^2).
    Integrating against e^(-|t|):
      N_II <<_{Q_0,θ,H,ν} Y^(1-2*θ) * M * X^(1+3*ν) = X^(1 - (1/2)*(2*θ - 1) + 3*ν).
  COMBINED_CLOSURE:
    With ν = (1/24)*(2*θ - 1)^2 [CLOSED_INTERNAL]:
      1 - (1/2)*(2*θ-1)^2 + 5*ν = 1 - (7/24)*(2*θ-1)^2 < 1 - (1/4)*(2*θ-1)^2,
      1 - (1/2)*(2*θ-1)   + 3*ν <= 1 - (3/8)*(2*θ-1)^2 < 1 - (1/4)*(2*θ-1)^2.
    => |ℬ(X)| <= N_I + N_II <<_{Q_0,θ,H} X^(1 - (1/4)*(2*θ-1)^2) = o(X / log X).
    Since |𝒟_{Q_0}(X)| >>_{Q_0} X/log X ([[E:EXT1_PNT_AP]]) and φ(Q_0) is fixed:
    (1 - o_{Q_0,θ,H}(1))*|𝒟_{Q_0}(X)| primes d ∈ 𝒟_{Q_0}(X) satisfy
      ∏_{χ (mod Q_0)} L(s, χ*χ_d) ≠ 0  on  {Re s >= θ, |Im s| <= H}  (in particular, infinitely many such d).
```
* **Vector:** `[Existential, AnalyticNT, ApproximateFE, 64, CLOSED_MOD_EXT(EXT0,EXT1,EXT9,EXT10), {N62, N63, EXT0, EXT1, EXT10} -> {N69}]`

### Node `N69` — Theorem 6.4 (`thm:rh-fixed-prime`): Fixed-Prime Filtered Cofinal-Window RH Criterion
```text
@(RHCriteria(RF)69E)
  !!execT300 $. ns{zeros of ζ in 0 < Re s < 1} $. @@(thm:rh-fixed-prime) laoo*** $. /16|Q_0
  SOCKETS: [[E:EXT0_ClassicalZetaL]]
  PREMISE_SOCKET:
    <<S:Cofinal_Rd>> := ∀ Q_0-admissible prime d ≡ Q_0/2 - 1 (mod Q_0), ∀ α ∈ (1/2, 1), ∀ Y_0 >= 2,
                        ∃ Y >= Y_0: ∀ y ∈ [Y, Y^(3/2)], R_d(y) <= y^(α-1)  [equiv. G_d(y) <= y^α] (`eq:cofinal-Rd`).
  TARGET: ∀ nontrivial zero ρ of ζ, Re ρ = 1/2.
  PROOF:
    1. Assume for contradiction ζ(ρ) = 0 with β := Re ρ ∈ (1/2, 1).
    2. Choose α, θ with 1/2 < α < θ < β < 1; set κ := θ - α > 0.
    3. Choose σ > 2 + (2 - θ)/(e^(c_tail) - 1) large enough that ρ ∈ D(σ, Δ_0) (Δ_0 := σ - θ).
    4. Apply N64 (Lemma 6.3) with H := Δ_0 to select a Q_0-admissible prime d such that
       ∏_{χ (mod Q_0)} L(z, χ*χ_d) ≠ 0 on {Re z >= θ, |Im z| <= Δ_0} ⊃ D(σ, Δ_0).
    5. By N44 (Prop. 4.2(3)-(4)), F_d = M[G_d] is meromorphic on D(σ, Δ_0) with simple poles only,
       every real pole in D(σ, Δ_0) has strictly positive residue, and ρ ∈ D(σ, Δ_0) is a pole with nonzero residue.
    6. Put f_d(s) := G_d(e^s) (s >= 0). Since |1 - χ_d(n)| <= 2:
       |G_d(y)| <= 2*y*log(y)*(1 + log y) + y*log(y) + |c_d|*y <= C_{G,d}*y^2  =>  |f_d(s)| <= C_{G,d}*e^(2s).
    7. For each cofinal window [Y, Y^(3/2)] from <<S:Cofinal_Rd>> for this d and α, set U := log Y:
       I_θ(f_d; U) <= ∫_U^(3U/2) e^(-κ*s) ds <= e^(-κ*U)/κ -> 0  =>  I_θ(f_d; U) <= 1 for arbitrarily large U.
    8. N56 (Thm. 5.1) implies F_d is holomorphic on D(σ, Δ_0), contradicting the pole at ρ.
    9. Hence Re ρ <= 1/2; reflection ρ ↦ 1 - conj ρ ([[E:EXT0_ClassicalZetaL]]) gives Re ρ = 1/2.
```
* **Vector:** `[Implication, AnalyticNT, Contradiction, 69, CONDITIONAL(<<S:Cofinal_Rd>>, EXT0, EXT1, EXT9, EXT10), {N02, N43, N44, N56, N64, EXT0, <<S:Cofinal_Rd>>} -> {N99}]`

---

# PART 7: COMPLETE EXTERNAL LITERATURE SOCKET REGISTRY & BIBLIOGRAPHY

Every external dependency in the manuscript is explicitly cataloged below so no hidden theorem is smuggled into any node.

| Socket ID | Rule Identifier | Exact Published Theorem / Citation | Used By Nodes |
| :--- | :--- | :--- | :--- |
| `[[E:EXT0]]` | `@(ExtLit(RF)00E)` | Baseline classical $\zeta(s)$ & Dirichlet $L(s,\chi)$ properties: meromorphic continuation to $\mathbb{C}$, Laurent expansion $\zeta(s) = (s-1)^{-1} + \gamma_E + O(s-1)$, functional equation $\xi(s)=\xi(1-s)$, and nonvanishing on $\mathrm{Re}\,s \ge 1$ (`davenport`, Chs. 4, 8, 12; `iwaniec-kowalski`, Chs. 4–5) | `N41`, `N44`, `N61`, `N63`, `N64`, `N69` |
| `[[E:EXT1]]` | `@(ExtLit(RF)01E)` | Prime Number Theorem & Mertens' estimate in fixed arithmetic progressions (`davenport`) | `N21`, `N34`, `N63`, `N64` |
| `[[E:EXT2]]` | `@(ExtLit(RF)02E)` | Chebyshev primorial bound $\log\prod_{p \le A} p = O(A)$ (also proved via `N25` Part 1) | `N21` |
| `[[E:EXT3]]` | `@(ExtLit(RF)03E)` | Thorner–Zaman (2024), Thm. 1.1 & (1.7)–(1.8): interval PNT in APs handling exceptional zeros (`thorner-zaman`) | `N21`, `N34` |
| `[[E:EXT4]]` | `@(ExtLit(RF)04E)` | Siegel's bound on exceptional zeros (`thorner-zaman`, (1.2)) | `N34` |
| `[[E:EXT5]]` | `@(ExtLit(RF)05E)` | Brun–Titchmarsh inequality in arithmetic progressions | `N34` |
| `[[E:EXT6]]` | `@(ExtLit(RF)06E)` | Heath-Brown (1995), Theorem 3: zero-density estimate for real primitive Dirichlet characters (`heath-brown-1995`) | `N35` |
| `[[E:EXT7]]` | `@(ExtLit(RF)07E)` | Hadamard partial-fraction expansion for $L'/L(s,\chi)$ & Mellin inversion contour shifting (`davenport`, Ch. 12) | `N36`, `N37` |
| `[[E:EXT8]]` | `@(ExtLit(RF)08E)` | Classical zero-free region for primitive Dirichlet characters (`iwaniec-kowalski`, Thm. 5.26) | `N37` |
| `[[E:EXT9]]` | `@(ExtLit(RF)09E)` | Heath-Brown (1995), Theorem 1: quadratic large sieve for odd squarefree integers (`heath-brown-1995`) | `N62` |
| `[[E:EXT10]]` | `@(ExtLit(RF)10E)` | Approximate functional equation for Dirichlet $L$-functions with weight $e^{u^2}$ (`iwaniec-kowalski`, Thm. 5.3 & Prop. 5.4) | `N64` |

### Exact Bibliography Records
* `BIB1` (`davenport`): H. Davenport, *Multiplicative Number Theory*, 3rd ed., Graduate Texts in Mathematics 74, Springer, New York, 2000.
* `BIB2` (`heath-brown-1995`): D. R. Heath-Brown, *A mean value estimate for real character sums*, Acta Arith. **72** (1995), no. 3, 235–275.
* `BIB3` (`iwaniec-kowalski`): H. Iwaniec and E. Kowalski, *Analytic Number Theory*, AMS Colloquium Publications 53, American Mathematical Society, Providence, RI, 2004.
* `BIB4` (`thorner-zaman`): J. Thorner and A. Zaman, *Refinements to the prime number theorem for arithmetic progressions*, Math. Z. **306** (2024), Paper No. 54 (`https://arxiv.org/abs/2108.10878`).

---

# PART 8: MASTER VECTORIZED NODE GRAPH & GLOBAL CLOSURE AUDIT (`N99`)

## 8.1 Master Vectorized Adjacency Table

| Node | Manuscript Reference | Rule/Exception ID | Feature Vector `[Shape, Material, Tool, Pri, Status]` | Edges |
| :--- | :--- | :--- | :--- | :--- |
| `N00` | Title & Abstract | `@(AWC(RP)00E)` | `[Root, Meta, Direct, 00, CLOSED_INTERNAL]` | `→ N01, N02, N10, N20, N24, N40, N50` |
| `N01` | Sec. 1.1 Summary | `@(AWC(DEF)01E)` | `[Def, RealAlg, Direct, 01, CLOSED_INTERNAL]` | `→ N10` |
| `N02` | Sec. 1.2 Summary | `@(AWC(DEF)02E)` | `[Def, MellinLaplace, Direct, 02, CLOSED_INTERNAL]` | `→ N40, N43, N50, N61, N69` |
| `N10` | Sec. 2 Params | `@(ScaleRed(DEF)10E)` | `[Def, RealAlg, Direct, 10, CLOSED_INTERNAL]` | `→ N11, N12` |
| `N11` | Prop. 2.1 | `@(ScaleRed(RF)11E)` | `[Biconditional, RealAlg, TermwiseAlg, 11, CLOSED_INTERNAL]` | `→ N12, N13, N16` |
| `N12` | Prop. 2.2(1) | `@(ScaleRed(RF)12E)` | `[Bound, RealAlg, Rounding, 12, CLOSED_INTERNAL]` | `→ N13, N16` |
| `N13` | Prop. 2.2(2) | `@(ScaleRed(RF)13E)` | `[Bound, RealAlg, TermwiseAlg, 13, CLOSED_INTERNAL]` | `→ N14, N15, N16` |
| `N14` | Prop. 2.2(3) | `@(ScaleRed(PRERF)14EScaleRedGATE14E)` | `[Implication, RealAlg, Direct, 14, CLOSED_INTERNAL]` | `→ N16` |
| `N15` | Prop. 2.2(4) | `@(ScaleRed(PRERF)15EScaleRedGATE15E)` | `[Implication, RealAlg, Direct, 15, CLOSED_INTERNAL]` | `→ N16` |
| `N16` | Sec. 2 Closure | `@(ScaleRed(RF)16E)` | `[Audit, RealAlg, ClosureCheck, 16, CLOSED_INTERNAL]` | `→ N27, N99` |
| `N20` | Sec. 3.1 Defs | `@(HostField(DEF)20E)` | `[Def, NumberTheory, Direct, 20, CLOSED_INTERNAL]` | `→ N21, N22, N23, N34` |
| `N21` | Prop. 3.1(1) | `@(HostField(RF)21E)` | `[Existential, AnalyticNT, CRT_PNT, 21, CLOSED_MOD_EXT(1,2,3)]` | `→ N22, N23, N34, N39` |
| `N22` | Prop. 3.1(2) | `@(HostField(RF)22E)` | `[Equality, GaloisAlg, QuadRecip, 22, CLOSED_INTERNAL]` | `→ N28, N33, N39` |
| `N23` | Prop. 3.1(3) | `@(HostField(RF)23E)` | `[Universal, NumberTheory, QuadRecip, 23, CLOSED_INTERNAL]` | `→ N39, N99` |
| `N24` | Sec. 3.2 Defs | `@(HostField(DEF)24E)` | `[Def, AnalyticNT, Direct, 24, CLOSED_INTERNAL]` | `→ N25, N28, N29, N36` |
| `N25` | Lem. 3.2(1)–(3) | `@(HostField(RF)25E)` | `[Bound, AnalyticNT, DiffLipschitz, 25, CLOSED_INTERNAL]` | `→ N27, N30, N36, N39` |
| `N27` | Lem. 3.2(4) | `@(HostField(PRERF)27EHostFieldGATE27E)` | `[Implication, RealAlg, DiffLipschitz, 27, CLOSED_INTERNAL]` | `→ N39, N99` |
| `N28` | Bridge Eq. (5) | `@(HostField(RF)28E)` | `[Equality, GaloisAlg, Orthogonality, 28, CLOSED_INTERNAL]` | `↦ N15; → N29, N39` |
| `N29` | Prop. 3.3(1) | `@(HostField(RF)29E)` | `[Equality, GaloisAlg, Orthogonality, 29, CLOSED_INTERNAL]` | `→ N31, N39` |
| `N30` | Prop. 3.3(2) | `@(HostField(PRERF)30EHostFieldGATE30E)` | `[Bound, AnalyticNT, DiffLipschitz, 30, CLOSED_INTERNAL]` | `→ N39, N99` |
| `N31` | Rem. 3.4 | `@(HostField(REM)31E)` | `[Bound, RealAlg, Direct, 31, CLOSED_INTERNAL]` | `→ N37, N39` |
| `N33` | `E_0` Char Split | `@(HostField(DEF)33E)` | `[Def, GaloisAlg, Direct, 33, CLOSED_INTERNAL]` | `→ N35, N36, N37, N38` |
| `N34` | Thm. 3.5 Step 1 | `@(HostField(STEP)34E)` | `[Bound, AnalyticNT, Sieve, 34, CLOSED_MOD_EXT(1,3,4,5)]` | `→ N35, N38` |
| `N35` | Thm. 3.5 Step 2 | `@(HostField(PRERF)35EHostFieldSTEP35E)` | `[Implication, AnalyticNT, ZeroDensity, 35, CLOSED_MOD_EXT(6)]` | `⇒ N36, N37, N38` |
| `N36` | Thm. 3.5 Step 3 | `@(HostField(STEP)36E)` | `[Bound, ComplexAnalysis, ContourShift, 36, CLOSED_MOD_EXT(7)]` | `→ N38` |
| `N37` | Thm. 3.5 Step 4 | `@(HostField(STEP)37E)` | `[Bound, ComplexAnalysis, ZeroFreeRegion, 37, CLOSED_MOD_EXT(7,8)]` | `→ N38` |
| `N38` | Thm. 3.5 Output | `@(HostField(RF)38E)` | `[Existential, AnalyticNT, Direct, 38, CLOSED_MOD_EXT(1,3..8)]` | `→ N39` |
| `N39` | Sec. 3 Closure | `@(HostField(RF)39E)` | `[Audit, AnalyticNT, ClosureCheck, 39, CLOSED_MOD_EXT(1..8)]` | `→ N99` |
| `N40` | Sec. 4.1 Defs | `@(MellinWit(DEF)40E)` | `[Def, MellinLaplace, Direct, 40, CLOSED_INTERNAL]` | `→ N41` |
| `N41` | Prop. 4.1 | `@(MellinWit(RF)41E)` | `[Equality, MellinLaplace, FubiniLaurent, 41, CLOSED_MOD_EXT(0)]` | `→ N47, N61` |
| `N43` | Sec. 4.2 Defs | `@(MellinWit(DEF)43E)` | `[Def, MellinLaplace, Direct, 43, CLOSED_INTERNAL]` | `→ N44, N62, N69` |
| `N44` | Prop. 4.2 | `@(MellinWit(RF)44E)` | `[Equality, MellinLaplace, FubiniLaurent, 44, CLOSED_MOD_EXT(0)]` | `→ N47, N69` |
| `N47` | Sec. 4 Closure | `@(MellinWit(RF)47E)` | `[Audit, MellinLaplace, ClosureCheck, 47, CLOSED_MOD_EXT(0)]` | `→ N99` |
| `N50` | `c_tail` Def | `@(PowerSum(DEF)50E)` | `[Bound, ComplexAnalysis, Direct, 50, CLOSED_INTERNAL]` | `→ N51, N52, N57` |
| `N51` | Thm. 5.1 Step 1 | `@(PowerSum(DEF)51E)` | `[Def, MellinLaplace, Direct, 51, CLOSED_INTERNAL]` | `→ N52, N53` |
| `N52` | Thm. 5.1 Step 2 | `@(PowerSum(STEP)52E)` | `[Bound, MellinLaplace, Direct, 52, CLOSED_INTERNAL]` | `→ N56` |
| `N53` | Thm. 5.1 Step 3 | `@(PowerSum(STEP)53E)` | `[Equality, ComplexAnalysis, ContourShift, 53, CLOSED_INTERNAL]` | `→ N54` |
| `N54` | Thm. 5.1 Step 4 | `@(PowerSum(STEP)54E)` | `[Existential, HarmonicPowerSum, PositivePowerSum, 54, CLOSED_INTERNAL]` | `→ N56` |
| `N56` | Thm. 5.1 Step 5 | `@(PowerSum(RF)56E)` | `[Nonexistence, ComplexAnalysis, Contradiction, 56, CLOSED_INTERNAL]` | `⊣ N52/N54 → N57, N61, N69` |
| `N57` | Sec. 5 Closure | `@(PowerSum(RF)57E)` | `[Audit, ComplexAnalysis, ClosureCheck, 57, CLOSED_INTERNAL]` | `→ N99` |
| `N61` | Thm. 6.1 | `@(RHCriteria(RF)61E)` | `[Implication, ComplexAnalysis, Contradiction, 61, CONDITIONAL(<<S:Cofinal_G>>,0)]` | `→ N99` |
| `N62` | Lem. 6.2 | `@(RHCriteria(RF)62E)` | `[Bound, AnalyticNT, CauchySchwarz, 62, CLOSED_MOD_EXT(9)]` | `→ N63, N64` |
| `N63` | Lem. 6.3 Type I | `@(RHCriteria(STEP)63E)` | `[Bound, AnalyticNT, CauchySchwarz, 63, CLOSED_MOD_EXT(0,1,9)]` | `→ N64` |
| `N64` | Lem. 6.3 Type II | `@(RHCriteria(RF)64E)` | `[Existential, AnalyticNT, ApproximateFE, 64, CLOSED_MOD_EXT(0,1,9,10)]` | `→ N69` |
| `N69` | Thm. 6.4 | `@(RHCriteria(RF)69E)` | `[Implication, AnalyticNT, Contradiction, 69, CONDITIONAL(<<S:Cofinal_Rd>>,0,1,9,10)]` | `→ N99` |
| `N99` | Global Audit | `@(AWC(AUDIT)99E)` | `[Audit, Meta, ClosureCheck, 99, CLOSED_MOD_EXT(0..10)]` | `Terminal` |

## 8.2 Complete Deterministic Reconstruction of Lean Companion Files

Feed this Markdown document to an AI agent or run the extractor below to generate `FirstGate.lean` and `WindowProject.lean` locally in their entirety:

```python
import pathlib, re
md = pathlib.Path("02_The_Riemann_Hypothesis_For_Dummies.md").read_text()
for path, code in re.findall(r"### File: `([^`]+)`\n\n```[a-z]+\n(.*?)\n```", md, re.S):
    p = pathlib.Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(code + "\n")
    print("Wrote", p)
```

### File: `FirstGate.lean`

```lean
import Mathlib

theorem absorb (x C a b G : Real) (hx : 0 < x)
    (base : G <= (C + 83) * x ^ a)
    (gate : C + 83 <= x ^ b) :
    G <= x ^ (a + b) := by
  calc
    G <= (C + 83) * x ^ a := base
    _ <= x ^ b * x ^ a :=
      mul_le_mul_of_nonneg_right gate
        (Real.rpow_pos_of_pos hx a).le
    _ = x ^ (a + b) := by rw [mul_comm, Real.rpow_add hx]

#print axioms absorb
```

### File: `WindowProject.lean`

```lean
import Mathlib

/- Book Two. Open this file only at the final project.
   A worked start, with the hypotheses visible in each theorem. -/
noncomputable section
namespace WindowProject

def CofinalG (G : ℝ → ℝ) : Prop :=
  ∀ α : ℝ, 1/2 < α → α < 1 →
  ∀ Y₀ : ℝ, 2 ≤ Y₀ →
  ∃ Y : ℝ, Y₀ ≤ Y ∧
    ∀ y : ℝ, Y ≤ y → y ≤ Y ^ (3/2 : ℝ) → G y ≤ y ^ α

def Admissible (Q₀ d : ℕ) : Prop :=
  Nat.Prime d ∧ d % Q₀ = (Q₀ / 2 - 1) % Q₀

def CofinalRd (Q₀ : ℕ) (R : ℕ → ℝ → ℝ) : Prop :=
  ∀ d : ℕ, Admissible Q₀ d →
  ∀ α : ℝ, 1/2 < α → α < 1 →
  ∀ Y₀ : ℝ, 2 ≤ Y₀ →
  ∃ Y : ℝ, Y₀ ≤ Y ∧
    ∀ y : ℝ, Y ≤ y → y ≤ Y ^ (3/2 : ℝ) → R d y ≤ y ^ (α - 1)

-- N15. First make the comparison at a common scale W.
theorem combine (G R Tq Td Tqd P B err C W : ℝ)
    (hB : 0 < B) (hP : P ≤ err) (he : err / B ≤ 80 * W)
    (hid : G = R - Tq + Td + Tqd)
    (hc : |P / B - R| ≤ C * W)
    (hq : |Tq| ≤ W) (hd : |Td| ≤ W) (hqd : |Tqd| ≤ W) :
    G ≤ (C + 83) * W := by
  have hpr := (div_le_div_of_nonneg_right hP hB.le).trans he
  linarith only [hid, hpr, (abs_le.mp hc).1,
    (abs_le.mp hq).1, (abs_le.mp hd).2, (abs_le.mp hqd).2]

-- N15. Absorb the comparison factor. The gate is an explicit input.
theorem absorb (x C a b G : ℝ) (hx : 0 < x)
    (base : G ≤ (C + 83) * x ^ a)
    (gate : C + 83 ≤ x ^ b) :
    G ≤ x ^ (a + b) := by
  calc
    G ≤ (C + 83) * x ^ a := base
    _ ≤ x ^ b * x ^ a :=
      mul_le_mul_of_nonneg_right gate (Real.rpow_pos_of_pos hx a).le
    _ = x ^ (a + b) := by rw [mul_comm, Real.rpow_add hx]

theorem witness (x ε eD eL G R Tq Td Tqd P B err C : ℝ)
    (hx : 1 ≤ x) (hε : 0 < ε) (hD : 0 ≤ eD) (hL : 0 ≤ eL)
    (hB : 0 < B) (hC : 0 ≤ C) (hP : P ≤ err)
    (he : err / B ≤ 80 * x ^ (1/2 + (eD + eL + 83/16) * ε))
    (hid : G = R - Tq + Td + Tqd)
    (hc : |P / B - R| ≤ C * x ^ (1/2 + 2 * ε))
    (hq : |Tq| ≤ x ^ (1/2 + ε))
    (hd : |Td| ≤ x ^ (1/2 + ε))
    (hqd : |Tqd| ≤ x ^ (1/2 + ε))
    (gate : C + 83 ≤ x ^ (29 * ε / 16)) :
    G ≤ x ^ (1/2 + (eD + eL + 7) * ε) := by
  let a : ℝ := 1/2 + (eD + eL + 83/16) * ε
  have h2 : 1/2 + 2 * ε ≤ a := by
    unfold a
    nlinarith [mul_nonneg hD hε.le, mul_nonneg hL hε.le]
  have hs : x ^ (1/2 + ε) ≤ x ^ a :=
    Real.rpow_le_rpow_of_exponent_le hx (by linarith)
  have ht : x ^ (1/2 + 2 * ε) ≤ x ^ a :=
    Real.rpow_le_rpow_of_exponent_le hx h2
  have base : G ≤ (C + 83) * x ^ a :=
    combine G R Tq Td Tqd P B err C (x ^ a) hB hP he hid
      (hc.trans (mul_le_mul_of_nonneg_left ht hC))
      (hq.trans hs) (hd.trans hs) (hqd.trans hs)
  have total : 1/2 + (eD + eL + 7) * ε = a + 29 * ε / 16 := by
    unfold a
    ring
  rw [total]
  exact absorb x C a (29 * ε / 16) G (by linarith) base gate

-- N56. The same j must serve all three inequalities.
theorem sharedIndex (M upper lower : ℕ → ℝ) (block : Set ℕ)
    (cap : ∀ j ∈ block, M j ≤ upper j)
    (swing : ∃ j ∈ block, lower j ≤ M j)
    (gap : ∀ j ∈ block, upper j < lower j) : False := by
  obtain ⟨j, hj, hit⟩ := swing
  exact (not_lt_of_ge (hit.trans (cap j hj))) (gap j hj)

-- N69. A fixed prime is chosen before asking for its windows.
theorem fixedPrime (Q₀ d : ℕ) (R : ℕ → ℝ → ℝ)
    (hd : Admissible Q₀ d) (h : CofinalRd Q₀ R) :
    CofinalG (fun y => y * R d y) := by
  intro α hα hα' Y₀ hY₀
  obtain ⟨Y, hY, win⟩ := h d hd α hα hα' Y₀ hY₀
  refine ⟨Y, hY, ?_⟩
  intro y hy hy'
  have hp : 0 < y := by linarith
  calc
    y * R d y ≤ y * y ^ (α - 1) :=
      mul_le_mul_of_nonneg_left (win y hy hy') hp.le
    _ = y ^ α := by
      rw [Real.rpow_sub hp, Real.rpow_one, mul_div_cancel₀ _ hp.ne']

#print axioms witness
#print axioms sharedIndex
#print axioms fixedPrime

end WindowProject
end
```

## 8.3 Node `N99` — Global 12-Point Closure Audit

```text
@(AWC(AUDIT)99E)
  Audit:
    1. Exact Claims       : PASS — All 14 numbered statements (Prop 2.1, Prop 2.2, Prop 3.1, Lem 3.2,
                            Prop 3.3, Rem 3.4, Thm 3.5, Prop 4.1, Prop 4.2, Thm 5.1, Thm 6.1, Lem 6.2,
                            Lem 6.3, Thm 6.4) encoded verbatim with zero omissions.
    2. Assumptions        : PASS — Baseline classical ζ/Dirichlet-L properties isolated as [[E:EXT0]] and
                            all 10 specialized literature theorems isolated as [[E:EXT1]]..[[E:EXT10]];
                            both RH criteria premises isolated as <<S:Cofinal_G>> and <<S:Cofinal_Rd>>.
    3. Quantifiers        : PASS — Uniformity of c(ε), C_L(ε), C_0, C_1, c_ρ, and tail thresholds preserved.
    4. Domains            : PASS — 0 < ε < 1/52, x >= 1, Y >= 3 (Lem 3.2(4)), 16 | Q_0, θ ∈ (1/2, 1),
                            √N < X/2 (Lem 6.2), and 1 ∈ Retained ∧ w_1 = 1 (Prop 3.3(2)) enforced by
                            explicit /guard and domain clauses.
    5. Exhaustive Cases   : PASS — MovingReal(E_0) partition (q-only vs d/qd), HostChars(E_0) 4-way split,
                            Thm 5.1 Cases 4a/4b (real vs nonreal nearest pole), Lem 6.3 Type I/II split.
    6. Well-Foundedness   : PASS — Dependency graph N00..N99 is strictly acyclic (DAG); every deduction/
                            exception edge u → v or u ⇒ v strictly satisfies Pri(u) < Pri(v), with
                            N28 ↦ N15 typed as Socket Instantiation.
    7. Contradictions     : PASS — Exact inequalities in N56 (C_0/Δ_0^j > C_0/Δ_0^j), N61, N69.
    8. Biconditionals     : PASS — Both directions verified in N11 (Prop 2.1) and N52 (σ-condition).
    9. Existence          : PASS — Admissible pairs (N21), good pairs (N35), positive power-sum index j (N54),
                            zero-avoiding Q_0-admissible prime d (N64).
   10. Empirical vs Thm   : PASS — No unproved empirical claim promoted to theorem; RH criteria remain
                            explicitly CONDITIONAL on <<S:Cofinal_G>> / <<S:Cofinal_Rd>>.
   11. No Circularity     : PASS — Bridge G(x) = R(x) - T_q + T_d + T_qd (N28) is purely algebraic;
                            no RH assumption enters N10..N57 or N62..N64.
   12. Edge Cases         : PASS — Removable singularity at z = 1 (N41, N44), ω_ν = -1 excluded since
                            σ + d_pole > 2 (N54), prime-power breakpoints handled (N25), imprimitive
                            Euler factors nonvanishing on Re z > 0 (N44, N63).
  SUMMARY PARTITION:
    CLOSED_INTERNAL (100% self-contained algebra & real/complex analysis, zero external sockets):
      Sections 2 (Prop 2.1, 2.2), 3.1(2)-(3), 3.2 (Lem 3.2, Bridge, Prop 3.3, Rem 3.4), and 5 (Thm 5.1).
    CLOSED_MOD_EXT(EXT0) (closed modulo baseline textbook ζ/Dirichlet-L continuation & Re s >= 1 nonvanishing):
      Section 4 (Prop 4.1, Prop 4.2) and Thm 6.1 (modulo <<S:Cofinal_G>>).
    CLOSED_MOD_EXT(EXT0..EXT10) (unconditional modulo cited literature [[E:EXT0]]..[[E:EXT10]]):
      Prop 3.1(1), Thm 3.5, Lem 6.2, Lem 6.3, and Thm 6.4 (modulo <<S:Cofinal_Rd>>).
```
* **Vector:** `[Audit, Meta, ClosureCheck, 99, CLOSED_MOD_EXT(EXT0,EXT1,EXT2,EXT3,EXT4,EXT5,EXT6,EXT7,EXT8,EXT9,EXT10), {N16, N23, N27, N30, N39, N47, N57, N61, N69} -> {}]`

