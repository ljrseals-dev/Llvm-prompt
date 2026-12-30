# Key Definition Bodies Extracted from Challenge.lean

All excerpts below are taken verbatim from the file present in this package.
Line numbers refer to the version downloaded 30 December 2026.

---

## 1. Structure `Selberg` and its RiemannHypothesis (≈ line 23753)

```lean
structure Selberg where
  a : ℕ → ℂ
  m : ℕ
  entire : ℂ → ℂ
  Q : ℝ
  gamma : Multiset (ℝ × ℂ)
  ω : ℂ
  one : a 1 = 1
  series : ∀ s : ℂ, 1 < s.re → LSeriesSummable a s ∧ entire s = (s - 1) ^ m * LSeries a s
  continuation : Differentiable ℂ entire ∧ ∃ ρ K : ℝ, 0 < ρ ∧ ∀ s, ‖entire s‖ ≤ K * Real.exp (‖s‖ ^ ρ)
  data : 0 < Q ∧ ‖ω‖ = 1 ∧ ∀ g ∈ gamma, 0 < g.1 ∧ 0 ≤ g.2.re
  equation : ∀ Φ : ℂ → ℂ, (∀ s, Φ s = (Q : ℂ) ^ s * (gamma.map fun g => Gamma (g.1 * s + g.2)).prod * (entire s / (s - 1) ^ m)) →
    ∀ s : ℂ, 0 < s.re → s.re < 1 → Φ s = ω * conj (Φ (1 - conj s))
  ramanujan : ∀ ε : ℝ, 0 < ε → a =O[atTop] fun n => (n : ℝ) ^ ε
  euler : ∃ (b : ℕ → ℂ) (θ : ℝ), θ < 1 / 2 ∧ (∀ n, ¬IsPrimePow n → b n = 0) ∧ (b =O[atTop] fun n => (n : ℝ) ^ θ) ∧
    ∀ s : ℂ, 1 < s.re → LSeriesSummable b s ∧ LSeries a s = exp (LSeries b s)

namespace Selberg
variable (F : Selberg)
def degree : ℝ := 2 * (F.gamma.map Prod.fst).sum
def conductor : ℝ := (2 * Real.pi) ^ F.degree * F.Q ^ 2 * (F.gamma.map fun g => g.1 ^ (2 * g.1)).prod
def RiemannHypothesis : Prop := ∀ s, F.entire s = 0 → s.re = 1 / 2 ∨ ∃ g ∈ F.gamma, ∃ n : ℕ, g.1 * s + g.2 = -n
end Selberg
```

**Note:** No root-level `def RiemannHypothesis` exists outside this namespace. No concrete inhabitant of type `Selberg` appears in Challenge.lean.

---

## 2. `GeneralLinearForms.Main.Laplace` (≈ line 4274)

```lean
def Laplace : Prop := ∀ (n N : ℕ) (φ : GL (Fin n) ℝ → ℂ),
  (∀ l, ClassicalForms.MaassFn N l φ → ∀ z ∈ l, z.re = 0) ∧
  ∀ c, ClassicalForms.LapFn N c φ → ∃ x : ℝ, c = x ∧ ((n : ℝ) ^ 3 - n) / 24 ≤ x
```

---

## 3. `SectionsAndComplements.Close.SpecialLinearHaarMeasure.Result` (≈ line 32041)

```lean
namespace SectionsAndComplements.Close.SpecialLinearHaarMeasure
open NumberField IsDedekindDomain MeasureTheory Matrix
def Has (n : ℕ) (k : Type) [Field k] [TopologicalSpace k] : Prop :=
  ∃ ν : Measure (GeneralLinearGroup.det : GL (Fin n) k →* kˣ).ker, ν.IsHaarMeasure
def Result : Prop := ∀ n : ℕ,
  (∀ (F : Type) [Field F] [NumberField F] (v : HeightOneSpectrum (𝓞 F)), Has n (v.adicCompletion F))
  ∧ Has n ℝ ∧ Has n ℂ
end SectionsAndComplements.Close.SpecialLinearHaarMeasure
```

---

## 4. `GaussianFoundations.Points.HardExampleExists` (≈ line 19042)

```lean
def IsExample (L : Lin) [World L] : Prop := ∃ (_ : Sheaves L) (_ : Places L) (_ : Integers.Large L)
  (k : Type) (_ : Field k) (_ : Ground k) (_ : CharZero k) (_ : Module k L.M) (_ : Scalars k L)
  (Θ : Integers.Theta L) (Z : Flow) (N : Integers.Cover Θ Z), Z.Lie ∧ N.field = Θ.field

def HardExampleExists : Prop := ∃ (L : Lin) (_ : World L), IsExample L ∧ Hard L
```

---

## 5. `MainClauses.ArithmeticGeometry.Congruence.SelbergBoundClassicalForms` (≈ line 31131)

```lean
def SelbergBoundClassicalForms : Prop :=
  (∀ (F : Type) [Field F] [NumberField F], (∀ n > 0, Selberg F n) ∧ Hyperbolic F ∧ Hecke F ∧
    ∀ k, ∃ (𝔫 : Ideal (𝓞 F)), ∃ χ μ f b, IsEigenform 𝔫 χ k μ f b)
  ∧ ∀ N > 0, Level N
```

---

## 6. Representative `GrandRiemann` (Lift variant, ≈ line 22006)

```lean
def GrandRiemann : Prop := IsRecs rec' ∧ ∀ (k : Fld) [NumberField k] (s : ℕ) (E : Fin s → Fld)
  [∀ i, NumberField (E i)] (f : ∀ i, Isob (E i)),
  (∀ i, k ≤ E i ∧ AutomorphicTensorProduct.Unit (f i)) →
  LocalParameters k f ∧ Nonempty (Parameters k f) ∧
  ∀ (m : ℕ) (r : L k f →* U m), (Continuous fun a : Dual k E (fun i => AutomorphicTensorProduct.rank (f i)) × Gal k => r ⟨a.1, a.2⟩) →
  ∃ (F : Constituents k) (Y : Isob k) (μ : Multiset ℂ) (C : ℝ) (η : ℂ) (Λ : ℂ → ℂ),
    ... ∧ (∀ z, Λ z = 0 → z.re = 1 / 2) ∧ ...
```

(Multiple overloaded `GrandRiemann` definitions exist; all quantify over internal objects.)

---

## 7. Packaging theorems (end of main Results block)

```lean
theorem ramanujan : type_of% @ramanujan_selberg := sorry
theorem riemannForMotives : (type_of% @purity_and_riemann_hypothesis) ∧ (type_of% @galois_to_automorphic) ∧ type_of% @hasse_weil_smooth_proper := sorry
theorem automorphyOfMotives : (type_of% @galois_to_automorphic) ∧ type_of% @hasse_weil_smooth_proper := sorry
theorem grandRiemann : (type_of% @riemann_hypothesis_standard_and_pairs) ∧ type_of% @riemann_hypothesis_automorphic_and_sato_tate := sorry
theorem eigenvalueOneQuarter : (type_of% @eigenvalue_one_quarter_implies_artin) ∧ type_of% @artin_type_implies_artin := sorry
```

---

*These excerpts are the primary evidence used in FINDINGS_AND_HISTORY.md.*
