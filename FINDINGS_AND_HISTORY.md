# Independent Semantic Audit of constantterm/gln
## Findings, History of the Investigation, and Independently Researchable Hypotheses

**Date of audit:** 29–30 December 2026  
**Primary artifact examined:** `Challenge.lean` (37 779 lines) from https://github.com/constantterm/gln  
**Audit method:** Direct extraction of definition bodies from the challenge file; no reliance on secondary summaries for the final verdicts.

---

## 1. History of the Live Work

### Phase 1 — Repository identification
- Located `constantterm/gln` (Lean 4 formalization of Langlands-related statements for GL_n over number fields).
- Confirmed scale: ~129 496 Lean files, ~18.16 million lines; Challenge.lean is the 37 779-line comparator that lists the obligations the library claims to discharge.
- Independent verification infrastructure: Andrew V. Sutherland’s two-machine checks at https://math.mit.edu/~drew/gln/ (as of late December 2026: 5/8 passed, 1 running, 2 inconclusive on export size, 0 rejected).
- Parallel non-vacuity / specification audit by ProjectDXAI (hexagon:2612.11274).

### Phase 2 — Acquisition of the challenge file
- Full download of `Challenge.lean` (1.84 MB) into a controlled sandbox.
- Supporting files obtained: README.md, LICENSE, lakefile.toml.
- Full repository too large for complete local mirror (~100 GB reported unpacked); analysis restricted to the challenge specification itself.

### Phase 3 — Extraction of Results.* obligations
- Located the 29 primary theorems in namespace `Results` (approximately lines 37 621–37 775).
- Identified packaging inflation: at least five of the 29 are pure `type_of%` conjunctions or duplicates of earlier obligations (`ramanujan`, `grandRiemann`, `riemannForMotives`, `automorphyOfMotives`, `eigenvalueOneQuarter`).

### Phase 4 — Semantic audit of definition bodies
Seven critical definitions were extracted and examined in full:

1. `Selberg` structure and `Selberg.RiemannHypothesis`
2. Multiple `GrandRiemann` variants
3. `GeneralLinearForms.Main.Laplace`
4. `SectionsAndComplements.Close.SpecialLinearHaarMeasure.Result`
5. `GaussianFoundations.Points.HardExampleExists`
6. `ArthurParameters.GenericIwahoriTemperedness`
7. `MainClauses.ArithmeticGeometry.Congruence.SelbergBoundClassicalForms`

### Phase 5 — Closure of the remaining open item
- Confirmed there is **no** root-level definition of `RiemannHypothesis` outside the `Selberg` namespace.
- Confirmed the `Selberg` structure is a faithful formalization of the classical Selberg-class axioms.
- Confirmed no concrete instance of type `Selberg` appears in Challenge.lean and no link from `F.entire` to Mathlib’s `riemannZeta` / `completedRiemannZeta` is present in the file.

---

## 2. Core Findings

### Formal status (kernel / comparator)
- Challenge.lean is syntactically and type-theoretically clean under the stated constraints (permitted axioms: `propext`, `Classical.choice`, `Quot.sound`).
- The larger library is claimed to discharge the exact obligations listed in Challenge.lean.
- Independent machine checks have not rejected any obligation; several remain in progress or are limited by export size.

### Semantic status (what the statements mean)
| Obligation / conjunct | Classification | Evidence |
|-----------------------|----------------|----------|
| `_root_.RiemannHypothesis` (via `Selberg.RiemannHypothesis`) | Bespoke schema | Critical-line property for an abstract entire function of Selberg type; no classical ζ-anchor in the file |
| `Model.GrandRiemann` family and siblings | Bespoke | Quantifies over internal `Isob`, `Parameters`, `Constituents`, `euler` objects |
| `GeneralLinearForms.Main.Laplace` | Partial | Classical-looking Maass eigenvalue lower bound \((n^3-n)/24\); predicates `MaassFn`/`LapFn` are internal |
| `SpecialLinearHaarMeasure.Result` | Classical (existence) | Uses Mathlib `MeasureTheory.Measure` + `IsHaarMeasure` on SL_n over locals / ℝ / ℂ |
| `HardExampleExists` | Non-vacuity | Explicit existence of a non-degenerate witness in `GaussianFoundations` |
| `GenericIwahoriTemperedness` | Partial | Temperedness in Arthur–Iwahori language |
| `SelbergBoundClassicalForms` | Partial | Selberg-type bound + eigenform existence inside internal classical-forms language |
| Packaging theorems | Duplicates | `type_of%` of earlier propositions |

**Central conclusion**  
The library proves a large, coherent set of obligations about a **bespoke model** that mirrors the *shape* of the classical Langlands / GRH / Ramanujan–Selberg programme. The semantic identification of those obligations with the classical conjectures is **not** established by the definition bodies present in Challenge.lean.

---

## 3. Independently Researchable Hypotheses

These hypotheses can be checked by any third party who obtains Challenge.lean (or the full repository) and Mathlib.

### H1 — Classical RH anchor
**Hypothesis:** There exists, somewhere in the full gln library (outside Challenge.lean), a concrete term `F₀ : Selberg` such that `F₀.entire` is definitionally or propositionally equal to a Mathlib-level completed Riemann zeta function (or a standard Dirichlet L-function).  
**How to test:** Search the full library for inhabitants of `Selberg` and for any occurrence of `riemannZeta` / `completedRiemannZeta` in the same file or import chain as a `Selberg` constructor.  
**Current status from Challenge.lean alone:** No such inhabitant or link is visible.

### H2 — GrandRiemann classicality
**Hypothesis:** The predicates `MainClauses.ArithmeticGeometry.Model.GrandRiemann`, `Lift.GrandRiemann`, etc., are provably equivalent (inside the library) to the classical Grand Riemann Hypothesis for automorphic L-functions of GL_n.  
**How to test:** Locate the definition bodies of the internal L-function constructors and compare their analytic properties with the standard definitions of automorphic L-functions (Godement–Jacquet, Rankin–Selberg, etc.).

### H3 — Laplace / Plancherel strength
**Hypothesis:** `GeneralLinearForms.Main.Laplace` is only an eigenvalue bound and does not entail a Plancherel inversion formula on GL_n(ℝ) or on the adele group.  
**How to test:** Inspect the surrounding definitions of `ClassicalForms.MaassFn` and `LapFn`; search for any statement that recovers a function from its spectral coefficients via an integral against a Plancherel measure.

### H4 — Non-vacuity interest
**Hypothesis:** The witness whose existence is asserted by `GaussianFoundations.Points.HardExampleExists` is mathematically non-trivial (i.e., not a degenerate or purely formal object).  
**How to test:** Extract the definition of `Hard` and `IsExample` and examine the concrete data of any term that satisfies them.

### H5 — Packaging count
**Hypothesis:** Of the 29 theorems in namespace `Results`, at least five add no new propositional content beyond earlier obligations.  
**How to test:** Expand every `type_of% @…` occurrence and compare the resulting propositions for definitional equality.

### H6 — Template B (DSP bridge) impossibility from these obligations
**Hypothesis:** No orthogonality / Plancherel / Parseval identity usable for a numerical MDCT energy-conservation check can be read off the Results.* block.  
**How to test:** Confirm that neither `Laplace` nor `SpecialLinearHaarMeasure.Result` supplies an explicit integral identity; any MDCT check must be constructed from ordinary harmonic analysis and labelled independently.

---

## 4. Theory Summary (Independently Verifiable)

1. **Selberg class formalization**  
   The structure `Selberg` correctly encodes the standard axioms of the Selberg class (Dirichlet series, analytic continuation of finite order, functional equation, Ramanujan bound, Euler product). Its associated `RiemannHypothesis` is the standard critical-line statement for that class.

2. **Challenge versus proof**  
   Challenge.lean is a *specification* of obligations (all currently `sorry`). The claim that the surrounding 129 k-file library discharges them is a separate, machine-checkable assertion being examined by Sutherland’s comparator and related tools.

3. **Name versus content**  
   Theorem names in the Results block are chosen to mirror classical conjectures. The mathematical content is determined solely by the definition bodies of the predicates that appear in those theorems. Where those bodies quantify over internal objects, the classical reading is not licensed by the text.

4. **Harmonic analysis contact**  
   The only classically grounded measure-theoretic statement is the existence of Haar measure on SL_n. No Plancherel formula, no explicit spectral expansion, and no finite-dimensional Parseval identity for an MDCT basis is present among the obligations examined.

---

## 5. Materials Included in This Package

| File | Description |
|------|-------------|
| `FINDINGS_AND_HISTORY.md` | This document |
| `PROMPT_FOR_LLVM_MODEL.md` | System + user prompt templates for formal + numerical reasoning models |
| `Challenge.lean` | Full 37 779-line comparator challenge file |
| `README.md` | Original repository README |
| `LICENSE` | License text |
| `lakefile.toml` | Lake build configuration |
| `KEY_DEFINITIONS.md` | Extracted definition bodies of the seven critical predicates |

All claims above can be re-verified by any researcher who opens `Challenge.lean` and searches for the named definitions.

---

## 6. Recommended Next Steps for Independent Researchers

1. Obtain the full gln repository (or at least the modules that define inhabitants of `Selberg`).
2. Discharge H1 by locating any concrete `F : Selberg` and inspecting `F.entire`.
3. Run or re-run the comparator checks against the current commit.
4. If a classical ζ-anchor is found, re-evaluate only the single conjunct `_root_.RiemannHypothesis`; the remainder of the Results block remains internal by the evidence currently in hand.
5. For any numerical / DSP work, treat the MDCT / Parseval identity as standard harmonic analysis, not as a corollary of the gln obligations.

---

*End of findings document.*
