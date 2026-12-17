# The Oka Property Is Completely Classified for Compact Complex Surfaces

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (First version: December 13, 2026; This version: December 17, 2026)  
**Preprint:** [Zenodo DOI 10.5281/zenodo.25175913](https://doi.org/10.5281/zenodo.25175913) | [Hexagon 2612.01934](https://hexagonmath.org/2612.01934)

## Summary

We complete the Oka classification of all compact complex surfaces, minimal and non-minimal, Kahler and non-Kahler. First, every minimal compact elliptic surface whose Campana orbifold base has nonnegative orbifold Euler characteristic — including all good and bad nonhyperbolic orbifolds such as Dolgachev surfaces, with or without a section — is Oka and remains Oka after deleting any finite set of points. Second, every compact Oka complex surface S (including projective and non-projective K3, Enriques, minimal Enoki, Hopf, Kodaira, and nonhyperbolic-base elliptic surfaces) has Oka complement S \ F for every finite F subset S; hence arbitrary iterated blow-ups preserve the Oka property, making it a complete bimeromorphic invariant of compact surfaces. Third, a compact complex surface is Oka if and only if it is Oka-1 (ruling out general-type Oka-1 projective varieties in every positive dimension). For compact Kahler surfaces, Oka, Oka-1, strong C^2-dominability, C^2-dominability, Campana specialness, and (kappa <= 1, pi_1 virtually abelian) are equivalent, establishing smooth diffeomorphism and deformation invariance. Elementary steps of the proofs are verified in Lean.

## Repository Contents

- `paper/oka_surfaces_complete_v2.pdf` — Manuscript (`v2`, 25 pages; MD5 `070bad5c1cfd5806325e4c62bd58412b`)
- `paper/oka_surfaces_complete_v2.tex` — Public LaTeX source (MD5 `d98abd1831678876a5fa2fedede7ce61`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Elementary steps are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_oka-surfaces-complete/tree/v2.01/lean) (Apache-2.0). At that tag, the sole compared theorem is Lemma 5.3 (strengthened, without the compactness of K), accompanied by 18 supporting declarations; Theorems 1–4 are not formalized.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).
