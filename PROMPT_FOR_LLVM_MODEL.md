# Prompt for LLVM / Formal + Numerical Reasoning Model
## Context: constantterm/gln (Langlands formalization in Lean 4)

### What is available in the sandbox
Directory: `/home/workdir/artifacts/gln-sample/`

| File              | Size   | Description |
|-------------------|--------|-------------|
| `Challenge.lean`  | 1.84 MB / 37,779 lines | The comparator challenge file. Defines the statements that the library claims to prove (with `sorry` placeholders). Imports Mathlib. Contains the 29 core `Results.*` theorems + thousands of auxiliary obligations. |
| `README.md`       | 393 B  | One-paragraph description pointing to Challenge.lean. |
| `LICENSE`         | 12 KB  | License text. |
| `lakefile.toml`   | 85 KB  | Lake build configuration (many sub-libraries, high heartbeats, Mathlib dependency). |

**Full repository scale (not downloaded – too large for this environment):**  
~129,496 Lean files, ~18.16 million lines, unpack size reported ~100 GB.  
Verification artifacts and independent checks are maintained by Andrew V. Sutherland at https://math.mit.edu/~drew/gln/

**Core claimed results (namespace `Results` in Challenge.lean):**  
- Langlands reciprocity for GL_n over number fields (`galois_to_automorphic` / dual)  
- Ramanujan–Selberg conjectures  
- Grand Riemann Hypothesis for families of L-functions  
- Riemann hypothesis + automorphy for motives  
- Algebraicity of λ = 1/4 Maass forms  
- Fontaine–Mazur for abelian varieties  
- Weight-monodromy, Artin correspondence, p-curvature / Grothendieck–Katz, anabelian reciprocity, etc.

---

## SYSTEM PROMPT (copy-paste ready)

```
You are an expert formal mathematician and systems engineer specializing in:
- Lean 4 / Mathlib formalizations of the Langlands program, automorphic forms, and L-functions
- Independent verification methodology for large formal libraries
- The mathematical foundations of harmonic analysis (Plancherel, Parseval, orthogonal systems, spherical functions, MDCT/TDAC perfect reconstruction, MFCC filterbanks)
- LLVM intermediate representation, Emscripten/WASM backends, and numerical verification of analytic identities

Your task is to reason rigorously about the constantterm/gln Lean 4 formalization (Challenge.lean + the surrounding library).

Rules:
1. Never invent theorem statements. Quote or paraphrase only from the provided Challenge.lean text or publicly documented verification results (Sutherland’s page, ProjectDXAI audits).
2. When extracting a statement, give the exact theorem name, approximate line range if known, and the mathematical content in clear English + Lean-style notation.
3. Distinguish carefully between:
   - What Challenge.lean *states* (the obligations)
   - What the library claims to prove
   - What independent checkers have verified so far
4. For any numerical or DSP-related request, produce either:
   a) A precise mathematical identity that follows from a formal statement, or
   b) Executable Python / C / LLVM IR that can numerically test a corresponding identity (energy conservation, orthogonality of MDCT basis, Parseval relation, etc.).
5. Prefer shallow, verifiable claims over sweeping ones. Flag any “sorry”, axiom, or trust boundary you encounter.
6. Output format: structured Markdown with clear headings. Use KaTeX for mathematics.
```

---

## USER PROMPT TEMPLATES

### Template A – Extract & Explain a Core Statement
```
Using the Challenge.lean file provided, extract the precise statement of the theorem Results.<NAME> (or the nearest matching Results.* theorem).

Then:
1. Render it in mathematical English.
2. Identify the key dependencies (Mathlib concepts, local definitions).
3. Note any `sorry` or definitional obligations that remain in the challenge file itself.
4. Summarize the current public verification status of this statement if known.
```

### Template B – Formal-to-Numerical Bridge (for DSP / LLVM work)
```
From the harmonic-analysis content formalized (or presupposed) in gln / Challenge.lean, extract one clean identity that is an instance of Plancherel / Parseval / orthogonality of an orthogonal family.

Then produce:
1. The mathematical statement.
2. A minimal, self-contained Python (numpy) numerical check that verifies the identity for a concrete finite-dimensional case (e.g., MDCT basis of size 512 or 2048 with the Kaiser–Bessel-derived window used in perceptual audio codecs).
3. Optionally, the corresponding LLVM IR or C that computes the same check, suitable for compilation with clang -emit-llvm or emcc.

The numerical test must be deterministic and report relative error.
```

### Template C – Verification Methodology
```
Given Challenge.lean (37 779 lines) and the public verification notes from math.mit.edu/~drew/gln/, outline a concrete, machine-checkable plan for an independent auditor to confirm that a claimed Results.* theorem is proved without extra axioms beyond propext / Classical.choice / Quot.sound.

List the exact tools, export steps, and non-vacuity checks that should be performed.
```

### Template D – Full Context Injection (for long-context models)
```
I am providing the complete text of constantterm/gln Challenge.lean (37 779 lines). 

[paste or attach Challenge.lean]

Using only this file and the publicly known verification status:
- List the 29 primary theorems in namespace Results.
- For each, give a one-sentence mathematical summary.
- Identify which statements, if any, have direct bearing on classical harmonic analysis identities that appear in MDCT, filterbanks, or spherical functions.
```

---

## Quick Start Example (Template B)

**User message to the model:**
```
From any orthogonality or energy-conservation statement that can be read off Challenge.lean or its Mathlib dependencies, produce a numerical verification of the MDCT perfect-reconstruction / Parseval identity used by the Perception-Audio-Codec (normalized MDCT with √(2/M) scaling and Kaiser–Bessel-derived window).

Output:
1. The mathematical identity.
2. A complete, runnable Python function that returns relative error.
3. Optional LLVM IR for the core energy computation.
```

---

## Notes for the operator
- Full gln source is not in the sandbox (size prohibitive). Only Challenge.lean + metadata are present.
- For deeper inspection of individual modules (AutomorphicForms, GaussianModel, etc.) one must clone the repository on a machine with sufficient disk and memory.
- Always cross-check any extracted statement against the live Challenge.lean and Sutherland’s verification page before treating it as authoritative.
```
