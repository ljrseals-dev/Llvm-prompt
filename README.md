# gln Independent Semantic Audit Package

Independent research package examining the challenge specification of  
[constantterm/gln](https://github.com/constantterm/gln) (Lean 4 formalization related to the Langlands programme).

## Contents

| File | Purpose |
|------|---------|
| `FINDINGS_AND_HISTORY.md` | Full history of the investigation, core findings, and six independently researchable hypotheses |
| `KEY_DEFINITIONS.md` | Verbatim extracts of the seven critical definition bodies from Challenge.lean |
| `PROMPT_FOR_LLVM_MODEL.md` | System + user prompt templates for formal/numerical reasoning models |
| `Challenge.lean` | Complete 37 779-line comparator challenge file |
| `LICENSE` | Original license text from the repository |
| `lakefile.toml` | Original Lake build configuration |
| `README.md` | This file |

## How to re-verify

1. Open `Challenge.lean`.
2. Search for the definitions listed in `KEY_DEFINITIONS.md`.
3. Compare against the claims in `FINDINGS_AND_HISTORY.md`.
4. For the open hypotheses (especially H1 — classical RH anchor), obtain the full gln repository and continue the search outside Challenge.lean.

## Attribution

- Original formalization: constantterm/gln authors.
- Independent machine verification infrastructure: Andrew V. Sutherland (https://math.mit.edu/~drew/gln/).
- This package: semantic audit of the challenge file only; no claims are made about the correctness of the surrounding proof library beyond what the public comparator status indicates.
