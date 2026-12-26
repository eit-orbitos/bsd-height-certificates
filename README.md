# Height certificates and saturation at two for rational points on elliptic curves

Toni Mladenovski and Mihail Mladenski · EIT Networks LLC, USA  
Preprint and reproducibility supplement · Paper XIX · R06.2 · 26 December 2026

[Zenodo DOI](https://doi.org/10.5281/zenodo.25659320) · [Project repository](https://github.com/eit-orbitos/bsd-height-certificates)

Start with `Paper_XIX_R06_2.pdf`. For the full evidence, extract `Paper_XIX_R06_2.zip` and enter the `Paper_XIX_R06_2` directory. The paper and source figures, LaTeX, code and archived results are distributed together. See LICENSE.md for terms and data credits.

## Reading a case

Open RESULTS_145.csv. A row such as case 002 identifies models/002.json, the complete record for 77709a1. The CSV gives each bundle's SHA-256, the ordered input digest, Sage rank, both GP rank bounds, rational torsion, quotient rank, final Arb depth and precision, and the corresponding Lean declaration. All paths below are relative to this directory.

## Verify the delivered files

Check the external ZIP sidecar in the download directory before extracting. Then enter the extracted Paper_XIX_R06_2 directory. These five commands read the retained data without modifying the snapshot. Python 3.12 suffices for the two scripts.

    sha256sum -c Paper_XIX_R06_2.pdf.sha256
    sha256sum -c SHA256SUMS
    python3 -I -B verify.py
    python3 -I -B export_models.py
    python3 -I -B transformations/check_transformations.py

The root manifest covers every other file in the snapshot, including subordinate manifests. The separate archive digest covers the whole ZIP. Unpack to a clean directory. The root verifier also rejects unexpected files, including newly generated build products. Perform any fresh runs on a separate working copy. The standalone PDF and archived PDF are the same retained bytes. The text and rendered pixels of all 15 retained pages were compared to the compiler output. Rebuilding LaTeX can produce different PDF metadata and different bytes.

## Evidence for 145 selected models

| Computation | Outcome | Principal output |
|---|---|---|
| Input reconstruction | 145 models, 547 points | cohort/NEW145_register.json |
| Exact height intervals | 547 strictly positive pivot lower bounds | cohort/NEW145_exact_interval_ldl.jsonl |
| SageMath 9.5 | All ranks, conductors, point checks and torsion orders match GP | evidence/NEW145_register.json.jsonl |
| Sage RealBallField | 295 attempts, 145 successes, 547 positive final pivots | Same file, attempts field |
| PARI/GP 2.17.2 | 101 intervals [3,3], 20 [5,5], 24 [6,6] | evidence/gp-NEW145_register.json.jsonl |
| Torsion and free quotient | 133 trivial, 11 cyclic of order 2, one Klein four. All 145 pass saturation at two | experiments/torsion_saturation.jsonl |
| Local heights | 547 pivot and 145 determinant enclosures lie inside both direct methods | localheight/cohort.jsonl |
| GP decimals | 145 printed determinants strictly inside the local intervals | comparison/cohort.csv |
| Lean 4.20.0 | 145 concrete statements and one count, all axiom-free | evidence/core.log and core_audit.log |
| Lean with Mathlib | Nine general implications checked with standard Lean dependencies where needed | evidence/focused.log and abstract_audit.log |

Three additional reference tuples in data/R02_reference_points.json overlap the sample curves. Their 14 pivots are reported separately. The 77709a1, E5 and E6 reference runs ended at depths 3, 6 and 5. The 145 cohort runs ended at depth 3 for 51 models, depth 4 for 50 and depth 5 for 44. All final ball results used 256 bits. Earlier inconclusive attempts remain in the logs.

This revision replays the archived native results. It does not claim a fresh native run. See evidence/PROVENANCE.md for the mapping from execution-time inputs to the distribution and the checks that preserve the arithmetic.

The record named finite_fields is the first-stage test under a trivial-torsion premise. Read free_quotient for the final decision. It removes the torsion image and addresses all 12 nontrivial cases. Source flags and historical status fields in the immutable input register and old three-curve receipts describe their original scope. The independent runs and their hashes are kept separately so the historical bytes remain verifiable.

## What the checks establish

NEW145 is a reconstruction from two anchors, 99 atlas rows and selected high-rank record tables. The source extracts are in cohort/source. No identity with a missing historical list or exhaustive census up to 250 billion has been established. Algebraic ranks use trusted software. Sage and GP can share components. A printed GP decimal inside a certified enclosure is a numerical cross-check. The supplied subgroup has odd index given full rank. The odd part of that index, analytic ranks, the arithmetic order of Sha and the global BSD identity have not been determined by this run.

The Lean kernel checks nonzero discriminants, cleared point equations and the positivity and order of exported rational pivot endpoints. The arithmetic construction of those enclosures is checked separately. The shared abstract module contains the three implications relevant to XIX and six companion lemmas. It uses the pinned Mathlib commit c211948581bde9846a99e32d97a03f0d5307c31e. The final run imported only the needed real-number and tactic modules. An earlier full import was stopped for I/O load and an intermediate malformed import was discarded. Only the corrected sources and their successful execution logs define this snapshot. The package provides Lean source, pinned toolchain files, runners and logs. It does not bundle the compiler, mathematical software distributions or the Mathlib cache.

## Reproduce in a working copy

    python3 -B -m unittest discover -s python -v
    python3 -B python/check_receipts.py
    python3 -B lean/audit_generation.py cohort
    bash lean/run_core.sh cohort
    bash lean/abstract/run_abstract.sh

The final focused check used lean/abstract/recheck.sh after dependency installation. The full runner obtains the pinned dependency and cache first. The native execution logs come from the same GitHub Codespace. Compiled GP 2.17.2 used the Debian upstream source pari_2.17.2.orig.tar.gz, SHA-256 7d30578f5cf97b137a281f4548d131aafc0cde86bcfd10cc1e1bd72a81e65061. Recreate independent output files from the project root with the indicated programs installed.

    export PYTHONPATH="$PWD/python"
    python3 -B cohort/build_new145.py
    python3 -B cohort/exact_interval_ldl.py cohort/NEW145_register.json > new-exact.jsonl
    sage -python native/sage05.py cohort/NEW145_register.json > new-sage.jsonl
    python3 -B native/pari05.py cohort/NEW145_register.json "$(command -v gp)" > new-gp.jsonl

For reference runs substitute data/R02_reference_points.json. Inspect native records for status and coverage even when the wrapper returns zero. The native scripts use plain JSON with one result per line. The exact replay generated identical cohort and rational pivot files. Native times can change.

See experiments/README.md, localheight/README.md and comparison/README.md for the separate arithmetic experiments. Run experiments/audit_table.py for the 14 shifted-matrix rows in Appendix B.

## Manuscript

From a separate working copy run

    cd papers/XIX
    tectonic Paper_XIX_R06_2.tex

The source reads two plots from experiments and the workflow figure from papers/XIX. The corresponding TikZ source is included. The PDF link inventory is in evidence/pdf_links.json. The two changes of generators in Appendix A can also be replayed separately with the standard library, as explained in transformations/README.md.
