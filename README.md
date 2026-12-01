# A general formula for Hardin's binary arrays proving Barker's conjectures

**Authors:** Haobo Ma, Wenlin Zhang

We prove Hardin's empirical quartic and Barker's conjectures in the FORMULA field of OEIS A202330, revision 8 (27 May 2018), by counting the entire two-parameter array A202335: for n,m>=1 its entry is 2+2*binomial(n+m+2,n+1)+binomial(n+m,n). The row-chain proof also establishes the empirical polynomials and conjectural generating functions and recurrences in A202331--A202334, both Kotesovec diagonal recurrences in A202329, and the first two column identities. Every fixed-width sequence has minimal eventual recurrence order equal to its width plus one.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24486987](https://doi.org/10.5281/zenodo.24486987)
- Concept DOI: [https://doi.org/10.5281/zenodo.24486986](https://doi.org/10.5281/zenodo.24486986)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [hardin-barker-a202330](https://mathesis-omega-research.apps.chrono-ai.fun/papers/hardin-barker-a202330?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A general formula for Hardin's binary arrays proving Barker's conjectures. Mathesis, version 2. https://doi.org/10.5281/zenodo.24486987

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/79dfe4f731baccd42dd3c56cf6331a0ddd3cafdb/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA202330.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/79dfe4f731baccd42dd3c56cf6331a0ddd3cafdb/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA202330.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/79dfe4f731baccd42dd3c56cf6331a0ddd3cafdb/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA202330.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/79dfe4f731baccd42dd3c56cf6331a0ddd3cafdb/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA202330.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/79dfe4f731baccd42dd3c56cf6331a0ddd3cafdb/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA202330.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
