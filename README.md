# Three Different Waits from One Starting List

**Michael S. Moniz** · Solo Artificial Intelligence Laboratory (S.A.I.L.)  
Preprint version 1.0 · December 2026 · Not peer reviewed  
[Author ORCID](https://orcid.org/0009-0002-7869-5183)

The starting recurrence is r ↦ a − r. At a common initial wait v ≥ 2, three distinct replacement costs first allow a difference between interlacing and a mirror. Four first allow three different waits. The paper constructs both gaps on a single replacement with arbitrarily large separation.

The least number of new entries at which interlacing can succeed while a mirror fails is 3v + 4 for arbitrary integer heights in [D, 2D]. Under the cost rule the minimum is 3v + 9. Up to order, its only attaining costs are v copies of 2 and the four costs 3, 3, 5, 6 with 2v − 4 additions. The cost restriction and the common old wait matter.

## Reading the files

Start with SAIL_Mixed_Costs_v1_0.pdf. Manuscript.txt contains the same text in a plain-text mathematical notation. In that file an underscore introduces a subscript, a caret introduces an exponent, and a vertical bar inside a pair separates its two multisets. In a list of costs repetitions are counted. A part in the programs is the corresponding cost minus one.

## Reproducing the checks

Use Python 3.10 or later with the standard library and Lean 4.19.0 with Std. No Mathlib installation is needed. Unzip first. Work from the directory containing Verify.py. Use the full path to the Lean executable in place of the last word of the first command if needed. Run the programs with ordinary Python settings, without optimization flags.

```text
python -I -X utf8 Verify.py --lean lean
python -I -X utf8 SmallCases.py
python -I -X utf8 Match.py
python -I -X utf8 AtMinimum.py
```

Verify.py checks the compiler version, builds each module in a temporary directory with a fresh Lean path and compares the reported dependencies of 203 declarations with a three-axiom allowance (propext, Classical.choice and Quot.sound). Its last line should read “PASS 35 modules, 203 mapped declarations”. The compiler platform and commit line may vary by installation. A declaration count includes supporting lemmas and conditional statements.

Each search program prints its results. Compare them with the corresponding UTF-8 files in expected. The first five lines of the two lower searches must agree. Case digests include the part list and the outcome for each inventory. AtMinimum.py invokes both decision procedures and compares every equality case individually. The programs perform exhaustive searches from scratch. These may take several minutes.

| Program | Calculation | Inventories | Mirror passes | Interlacing without a mirror |
| --- | --- | ---: | ---: | ---: |
| SmallCases.py and Match.py | Same lower ranges by two methods | 70,894 | 2,655 | 0 |
| AtMinimum.py | At equality for v from 2 to 7 | 56,490 | 1,970 | 6 |

The two lower methods cover the same inventories, so count those cases only once. In the auxiliary output of SmallCases.py, W12 denotes a separate check at v = 2 and at most 16 fixed entries. The six equality successes are one per wait.

## Scope of the proofs

- Sections 1–5 use AllRules for the integer transfer, scale assumptions, cost bound and sharp zero-wait minimum. The earlier modules in the build supply the ordering, compression, parity and capacity arguments. The extension to real lengths with integer heights is a written proof.
- Sections 6–10 use a written geometric reduction and divisibility argument. Flat, ThreeValues, ThreeWaits and FourValues check supporting integer statements and the normalized examples. They do not by themselves formalize the entire classification.
- Section 11 uses ShortSide and TenPlus. Sections 12–14 use Fifteen, SeedPrice, Peel, CostScale and UniqueCost. The construction and its waits at D = 20 are independent of both finite searches.
- The statement UniqueCost.minimum_and_equality explicitly assumes Peel.Small for the exclusions below the bound and UniqueCost.ThroughSeven for necessity at equality. Section 15 and the Python programs supply the finite computations outside Lean. UniqueCost.classify uses only the second hypothesis. This is a computer-assisted theorem with partial formal verification.

The SHA256SUMS file covers every other file in this directory tree using the bytes supplied in the ZIP. File line endings matter for this integrity check.

## Attribution and licenses

The paper builds on [How Many Copies Until a Mirror?](https://doi.org/10.5281/zenodo.25392973). The paper and manuscript text carry CC BY-NC-SA 4.0. The verification code and accompanying verification materials use Apache 2.0. See NOTICE and LICENSE. The last page of the manuscript describes the AI assistance.
