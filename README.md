# The Oka Property Is Completely Classified for Compact Complex Surfaces

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026 UTC; mathematics unchanged since `v2`, Palomar registry link added)
**Preprint:** [Zenodo DOI 10.5281/zenodo.25175913](https://doi.org/10.5281/zenodo.25175913) | [Hexagon 2612.01934](https://hexagonmath.org/2612.01934)

## Summary

We complete the Oka classification of all compact complex surfaces, minimal and non-minimal, Kahler and non-Kahler. First, every minimal compact elliptic surface whose Campana orbifold base has nonnegative orbifold Euler characteristic — including all good and bad nonhyperbolic orbifolds such as Dolgachev surfaces, with or without a section — is Oka and remains Oka after deleting any finite set of points. Second, every compact Oka complex surface S (including projective and non-projective K3, Enriques, minimal Enoki, Hopf, Kodaira, and nonhyperbolic-base elliptic surfaces) has Oka complement S \ F for every finite F subset S; hence arbitrary iterated blow-ups preserve the Oka property, making it a complete bimeromorphic invariant of compact surfaces. Third, a compact complex surface is Oka if and only if it is Oka-1 (ruling out general-type Oka-1 projective varieties in every positive dimension). For compact Kahler surfaces, Oka, Oka-1, strong C^2-dominability, C^2-dominability, Campana specialness, and (kappa <= 1, pi_1 virtually abelian) are equivalent, establishing smooth diffeomorphism and deformation invariance. Key deductions and supporting results are verified in Lean.

## Repository Contents

- `paper/oka_surfaces_complete_v3.pdf` — Manuscript (`v3`, 25 pages; MD5 `b41e5ffc09dfdc6fa4d003e5c159097a`)
- `paper/oka_surfaces_complete_v3.tex` — Public LaTeX source (MD5 `9c2e8bf1db18ee1a128f95a4a9ee0cfb`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Key deductions and supporting results are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_oka-surfaces-complete/tree/v2.01/lean) (Apache-2.0). The single theorem compared with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000049`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000049&version=1) (December 18, 2026) covers only the concave barrier theorem (strengthening Lemma 5.3, without compactness of K); supporting declarations at `v2.01` remain separate from that single registered comparison.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:40 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
