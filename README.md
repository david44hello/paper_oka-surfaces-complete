# The Oka Property Is Completely Classified for Compact Complex Surfaces

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v5` (2026-12-23)  
**Permanent record:** https://mathpreprints.org/ALZQW.PEVBC  
**Preprint (Zenodo, v5):** https://doi.org/10.5281/zenodo.25582435  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25175913  
**Hexagon Math:** https://hexagonmath.org/2612.01934

## Abstract

We complete the Oka classification of all compact complex surfaces, minimal and non-minimal, Kähler and non-Kähler. First, every minimal compact elliptic surface whose Campana orbifold base has nonnegative orbifold Euler characteristic—including all good and bad nonhyperbolic orbifolds such as Dolgachev surfaces, with or without a section—is Oka and remains Oka after deleting any finite set of points. Second, every compact Oka complex surface S (including projective and non-projective K3, Enriques, minimal Enoki, Hopf, Kodaira, and nonhyperbolic-base elliptic surfaces) has Oka complement S \ F for every finite F ⊂ S; hence arbitrary iterated blow-ups preserve the Oka property, making it a complete bimeromorphic invariant of compact surfaces. Third, a compact complex surface is Oka if and only if it is Oka-1 (ruling out general-type Oka-1 projective varieties in every positive dimension). For compact Kähler surfaces, Oka, Oka-1, strong C2-dominability, C2-dominability, Campana specialness, and (κ ≤ 1, π1 virtually abelian) are equivalent, establishing smooth diffeomorphism and deformation invariance.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_oka-surfaces-complete/tree/v2.01/lean (checked with lake comparator using nanoda 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000049&version=1 ). The one checked statement (the concave lattice-barrier strengthening of Lemma 5.3 apart from compactness on an elliptic curve, proving barrier sufficiency and support necessity in any additive abelian group with a translation-invariant metric, finite move set, and positive margin, minimal-support existence when every move has infinite additive order, and sharp local and global equivalences when the metric is nondiscrete) is proved unconditionally using only Lean's three standard axioms. Compactness on a compact elliptic curve, the K3 sewing construction, the Stein-fibration arguments, and the unconditional Oka surface classification statements of Theorems 1–4 are not formalized as stated.

## Contents

- `paper/oka_surfaces_complete_v5.pdf`: the paper (v5, 26 pages).
- `paper/oka_surfaces_complete_v5.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:40 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 10:55:33 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981310** (`2026-12-23 13:40:58 UTC`)
- **`v5`** — [`timestamps/v5/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v5/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v5/SHA256SUMS.txt`](https://github.com/david44hello/paper_oka-surfaces-complete/blob/main/timestamps/v5/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 22:20:17 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981359** (`2026-12-23 23:27:11 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
