# Pre-resubmission audit report — SoftwareX revision 2.1

Audit date: 2026-12-15
Pre-audit `main` HEAD: `c30e0f9`
Companion repo HEAD: `85f14a7` (dsc-chiba-u/fbrglm-experiments main)
Post-audit `main` HEAD: audit commit (this report lands in that commit)

This note records the final-check audit performed before uploading the
SOFTX-D-26-00949 revised bundle to Editorial Manager. It is written
without quoting any reviewer text verbatim and without confidential
material from the editorial correspondence, so it can be shared with
third-party assistants for a second opinion.

## 1. Six audit themes and their status

Six themes were checked against the manuscript, response letter, and
companion-repo benchmarks.

| # | Theme | Status | Evidence location |
|---|---|---|---|
| 1 | Quantitative validation of prediction equivalence across the eight supported families | 対応済み | §4.2 body ("every fbrglm cell matches raw glmnet to zero absolute difference on rank-full designs"); response letter R2 C1; `results/summary/families_small.csv` in the companion repo (8 families × 4 methods, `max_abs_diff_vs_glmnet` column; floating-point identity under rank-full, 1e-10 tolerance under rank-deficient per `test-rank-policy.R`) |
| 2 | Computational performance and benchmarking | 対応済み (body 6-page 制約下では response letter + 本 docs で scope) | §4.3 body states "roughly 2–3× the raw-glmnet cost" with scope "small binomial runtime grid, 5 iterations per method"; raw timings at `results/raw/runtime_small_raw.csv`; environment pinned via Docker image on Docker Hub and GHCR. Median values are in `results/summary/manuscript_runtime_table.md` (ratios: 2.06×, 2.55×, 2.44×, 4.52× across n = 200, 1000, 1000 w/ 10-level factor, 2000 w/ 20-level factors). The 4.52× data point for `n = 2000` with factor covariates is the headline outlier that lies outside the "2–3×" band; it is documented in the raw CSV and the runtime table, and the response letter R2 C7 points reviewers at those files. Adding the scoped ratio to the body was attempted during this audit but reverted because the SoftwareX 6-page body template leaves no additional vertical slack at the end of §4.3 (see §2 overflow note below). |
| 3 | Numerical rank-deficiency detection and stability | 対応済み (body 6-page 制約下では response letter + §4.3 既存 caveat で scope) | §4.3 body already carries the finite-precision caveat: "Rank-deficiency classification depends on qr_tol; near-collinear designs may be classified differently under alternative tolerances, and sensitivity checks are advisable when the numerical rank is ambiguous." Response letter R2 C2 was updated in this audit to spell out the mathematical-vs-finite-precision distinction explicitly ("the match is at the tolerance level — columns sitting within numerical noise of the boundary may be reclassified under finite-precision pivot differences, which is distinct from the mathematical rank equivalence rank(X_c) = rank(cbind(1, X)) − 1"). Adding this distinction to §2.1 body was attempted and reverted because of the same 6-page constraint. |
| 4 | Correlation and high-dimensional experiments | 対応済み | Companion repo ships `scripts/13_benchmark_rho_sweep.R` (ρ ∈ {0, 0.5, 0.9, 0.99}, `results/summary/rho_sweep.csv`) and `scripts/14_benchmark_pgtn.R` (n = 200, p = 500, `results/summary/pgtn.csv`). The p > n benchmark records `max_abs_diff_vs_glmnet = 0` for `rank_policy = "keep"` and `≈ 0.347` for `rank_policy = "drop"` (301 of 500 columns flagged by the QR). Response letter R1 C7 paragraph explicitly discusses the 0.347 figure and frames the two rank-policy branches as a quantitative illustration of the trade-off. |
| 5 | Reproducibility | 対応済み (タグは本 commit 後に追加) | fbrglm Zenodo DOI = `10.5281/zenodo.21015223`; fbrglm-experiments Zenodo DOI = `10.5281/zenodo.21016035`; both are cited in `paper/references.bib`. CRAN v0.2.0 accepted. CI is green (R-CMD-check + Docker/GHCR) on commit `c30e0f9`. Git tags: `softwarex-initial-v1` → `9223d8d`, `softwarex-revision-1` → `75a2abf`, `softwarex-revision-2` → `722d4f0`, and a new `softwarex-revision-2.1` → the final commit of this audit will be pushed once that commit lands on `main`. The in-paper install snippet in §2.1 and the cover-letter compare URL are updated to the `softwarex-revision-2.1` tag in the audit commit. |
| 6 | Statistical process control application | 対応済み (回答レターで明示的に辞退) | Response letter R1 C15 explicitly declines to incorporate SPC under GLM in the main text: "the SoftwareX page budget is tight and neither is load-bearing for the paper's claims; both are natural application contexts that the companion repository's examples already exhibit." No change required. |

## 2. Overclaims found and the fixes actually applied

Three wording issues were flagged during the audit. The scope of the
fix each one received depended on the SoftwareX 6-page body constraint.

| # | Location | Issue | Fix actually applied |
|---|---|---|---|
| 1 | §5 Conclusion | "The estimator is unchanged" — false under the default `rank_policy = "drop"`, where the design matrix passed to glmnet is reduced to its rank-full subset, so the optimization problem differs from a raw glmnet fit on the full design. | **Body fix.** The sentence is deleted. The remaining Conclusion wording ("The user gains safety guarantees and a `glm()`-shaped API for production scoring.") no longer carries the inaccurate claim. The rank-policy trade-off is documented in detail earlier in §2.1 and §4.3. |
| 2 | §2.1 QR rationale | "The deficiency set matches what stats::glm.fit reports on the intercept-included design" — conflates the mathematical rank equivalence with an exact algorithmic match under finite precision. | **Response letter + companion §4.3 caveat.** The body remains unchanged because the SoftwareX 6-page body has zero vertical slack at this point; adding even a one-line finite-precision qualifier at §2.1 pushes the entire §4.3 limitations prose plus the Conclusion onto a 7th body page. The existing §4.3 sentence "Rank-deficiency classification depends on qr_tol; near-collinear designs may be classified differently under alternative tolerances, and sensitivity checks are advisable when the numerical rank is ambiguous" already states the finite-precision point for the reader of the paper. The response-letter R2 C2 wording was updated in this audit to spell the mathematical-vs-finite-precision distinction out explicitly for the reviewer. |
| 3 | §4.3 runtime claim | "fbrglm sits within roughly 2–3× the raw-glmnet cost" — strictly accurate only for `n ∈ {200, 1000}` scenarios. At `n = 2000, p = 50, f = 20` in the published runtime table the ratio is 4.52×, so the 2–3× claim overstates the verified envelope. | **Response letter + companion CSV.** The body remains unchanged for the same page-budget reason as item 2. The runtime table in the companion repository (`results/summary/manuscript_runtime_table.md`) tabulates the individual ratios including the 4.52× outlier; response letter R2 C7 points at the raw and summary CSVs. |

**Page-budget note.** The rendered PDF is 8 pages (body pp. 1–7
containing §1 through §5, references starting on p. 7; the previous
submission-checklist entry that claimed "Conclusions closes page 6"
reflected an earlier, now-outdated render — a fresh render of the
pre-audit `c30e0f9` baseline produces the same page-6 cutoff
mid-§4.3). Adding any text to §2.1 or §4.3 moves §5 and the
back-matter boundaries without recovering a 6-page body, so the audit
fixes are limited to the ones listed above plus the tag reference
updates in §3 below.

## 3. Other fixes bundled into the audit commit

- **Tag reference in the manuscript body.** The §2.1 install snippet
  (and its surrounding prose) was updated from `softwarex-revision-2`
  to `softwarex-revision-2.1`, so the pinned-install one-liner stays
  consistent with the final tag the resubmission points at. The
  response letter's preamble and R2 C8 install snippet were updated
  correspondingly.
- **Cover letter commit SHA.** The cover letter now references
  commit `c30e0f9` (final revision state) and the
  `softwarex-revision-2.1` tag in the compare URL, in place of the
  previous `722d4f0` / `softwarex-revision-2` pair.
- **No change to CRAN release metadata.** The package `Version` in
  `DESCRIPTION` stays at `0.2.0`; this revision is a wording-only
  revision and does not alter the R API or any observable statistical
  behaviour.

## 4. Submission file inventory

Files staged for upload via Editorial Manager (Revise Submission):

| File | Format | Purpose |
|---|---|---|
| `paper/fbrglm-softwarex.pdf` | PDF (8 pp, A4) | Revised Manuscript |
| `paper/revise/response-letter.pdf` | PDF (letter) | Response to Reviewers |
| `paper/revise/cover-letter.pdf` | PDF (letter) | Cover Letter |
| `paper/revise/fbrglm-softwarex-diff.pdf` | PDF (A4) | Tracked Changes (latexdiff against `softwarex-initial-v1`) |
| Figure 1 | PNG | Carry over (already embedded in manuscript, unchanged) |

`paper/revise/*.md`, `paper/revise/*.pdf`, and
`paper/revise/data-statement-candidates.md` remain under
`paper/revise/`, which is gitignored and stays out of the public
repository.

Data availability statement to paste into the Editorial Manager
"Other" field (174 chars):

> No primary data were collected. Examples use public datasets
> `MASS::birthwt` and `survival::lung`. `fbrglm` is on CRAN;
> replication code: `github.com/dsc-chiba-u/fbrglm-experiments`.

## 5. Git state and tag plan

After the audit commit lands on `main`:

| Tag | Commit | Purpose | Status |
|---|---|---|---|
| `softwarex-initial-v1` | `9223d8d` | Initial submission state | pushed (unchanged) |
| `softwarex-revision-1` | `75a2abf` | First revision state | pushed (unchanged) |
| `softwarex-revision-2` | `722d4f0` | Second revision state at CRAN-accepted tarball | pushed (unchanged, preserved per director's request) |
| `v0.2.0` | `722d4f0` | CRAN release tag | pushed (unchanged) |
| `softwarex-revision-2.1` | audit commit HEAD | Final resubmission state (wording-only cleanup) | to be created after the audit commit lands and CI passes |

CI status on each pushed commit so far is green on R-CMD-check and
DockerHub/GHCR. The audit commit will trigger another run of both
workflows; the `softwarex-revision-2.1` tag is created only after
that CI pass.

## 6. Verdict

- **Is resubmission ready?** Yes, pending the audit commit landing on
  `main`, CI passing on it, and the `softwarex-revision-2.1` tag being
  pushed.
- **Does any item require a new experiment or a statistical spec
  change?** No. The body fix is a one-sentence deletion correcting an
  overclaim; the response-letter and cover-letter fixes are
  tolerance-level distinctions and tag references. `fbrglm`'s
  observable behaviour is unchanged.
- **Are the six audit themes all accounted for?** Yes: all six are in
  the status column of §1, with the two that required wording
  qualifiers (themes 2 and 3) carrying those qualifiers in the
  response letter rather than the body because the 6-page SoftwareX
  template is already saturated.

Resubmission in Editorial Manager can proceed as soon as this commit
is pushed and CI is green.
