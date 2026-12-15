# Pre-resubmission audit report — SoftwareX revision 2.1

Audit date: 2026-12-15
Pre-audit `main` HEAD: `c30e0f9`
First audit commit (wording for §5 only): `c6fcaf6`
Second audit commit (also §2.1 and §4.3 subtract-only fixes): landed as the commit this report ships in
Companion repo HEAD: `85f14a7` (dsc-chiba-u/fbrglm-experiments main)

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
| 2 | Computational performance and benchmarking | 対応済み (本文 range 更新 + response letter + 本 docs) | §4.3 body now reads "`fbrglm` sits at a median 2.1–4.5× the raw-`glmnet` cost" (in place of the earlier "roughly 2–3×"), which is the empirical range of the per-scenario medians 2.06, 2.55, 2.44, 4.52 recorded in `results/summary/manuscript_runtime_table.{md,csv}` across the four scenarios (`n=200, p=5`; `n=1000, p=20`; `n=1000, p=20, 10-level factor`; and `n=2000, p=50, 20-level factors`). Raw per-iteration timings are at `results/raw/runtime_small_raw.csv`; environment pinned via Docker image on Docker Hub and GHCR; `scripts/11_benchmark_runtime_small.R` runs 5 iterations per method/scenario. The response letter (R1 C9, R2 C7) now cites the same empirical range. |
| 3 | Numerical rank-deficiency detection and stability | 対応済み (本文 overclaim 削除 + response letter + §4.3 既存 caveat) | §2.1 body now carries only the mathematical rank equivalence `rank(X_c) = rank(cbind(1, X)) − 1` [Golub & Van Loan 2013]; the earlier claim that "the deficiency set matches what `stats::glm.fit` reports on the intercept-included design" has been removed because it conflated the mathematical rank equivalence with an exact algorithmic match under finite precision. §4.3 body keeps the finite-precision caveat "Rank-deficiency classification depends on `qr_tol`; near-collinear designs may be classified differently under alternative tolerances, and sensitivity checks are advisable when the numerical rank is ambiguous." Response letter R2 C2 spells out the full mathematical-vs-finite-precision distinction ("the match is at the tolerance level — columns sitting within numerical noise of the boundary may be reclassified under finite-precision pivot differences, which is distinct from the mathematical rank equivalence rank(X_c) = rank(cbind(1, X)) − 1"). |
| 4 | Correlation and high-dimensional experiments | 対応済み | Companion repo ships `scripts/13_benchmark_rho_sweep.R` (ρ ∈ {0, 0.5, 0.9, 0.99}, `results/summary/rho_sweep.csv`) and `scripts/14_benchmark_pgtn.R` (n = 200, p = 500, `results/summary/pgtn.csv`). The p > n benchmark records `max_abs_diff_vs_glmnet = 0` for `rank_policy = "keep"` and `≈ 0.347` for `rank_policy = "drop"` (301 of 500 columns flagged by the QR). Response letter R1 C7 paragraph explicitly discusses the 0.347 figure and frames the two rank-policy branches as a quantitative illustration of the trade-off. |
| 5 | Reproducibility | 対応済み (タグは本 commit 後に移動予定) | fbrglm Zenodo DOI = `10.5281/zenodo.21015223`; fbrglm-experiments Zenodo DOI = `10.5281/zenodo.21016035`; both are cited in `paper/references.bib`. CRAN v0.2.0 accepted. CI is green (R-CMD-check + Docker/GHCR) on commit `c30e0f9` and `c6fcaf6`. Git tags: `softwarex-initial-v1` → `9223d8d`, `softwarex-revision-1` → `75a2abf`, `softwarex-revision-2` → `722d4f0` (preserved per director's instruction, not moved), and `softwarex-revision-2.1` currently at `c6fcaf6` (will be force-updated to point at the audit-2 commit this report ships in, subject to user approval, because the audit-2 commit supersedes it with wider body fixes). The in-paper install snippet in §2.1 and the cover-letter compare URL point at `softwarex-revision-2.1`. |
| 6 | Statistical process control application | 対応済み (回答レターで明示的に辞退) | Response letter R1 C15 explicitly declines to incorporate SPC under GLM in the main text: "the SoftwareX page budget is tight and neither is load-bearing for the paper's claims; both are natural application contexts that the companion repository's examples already exhibit." No change required. |

## 2. Overclaims found and the fixes actually applied

Three wording issues were flagged during the audit. After an initial
subtract-only §5 edit (commit `c6fcaf6`) a second-opinion review from
ChatGPT dot pointed out that §2.1 and §4.3 can be fixed in the body
with subtract-only edits too (no net addition, no overfull). All
three fixes now live in the body.

| # | Location | Issue | Fix actually applied |
|---|---|---|---|
| 1 | §5 Conclusion | "The estimator is unchanged" — false under the default `rank_policy = "drop"`, where the design matrix passed to glmnet is reduced to its rank-full subset, so the optimization problem differs from a raw glmnet fit on the full design. | **Body fix (commit `c6fcaf6`).** The sentence is deleted. The remaining Conclusion wording ("The user gains safety guarantees and a `glm()`-shaped API for production scoring.") no longer carries the inaccurate claim. The rank-policy trade-off is documented in detail earlier in §2.1 and §4.3. |
| 2 | §2.1 QR rationale | "The deficiency set matches what `stats::glm.fit` reports on the intercept-included design" — conflates the mathematical rank equivalence with an exact algorithmic match under finite precision. | **Body fix (this audit commit).** The clause after `[@golub2013matrix]` is deleted so the sentence stops at the mathematical rank equivalence. The §4.3 body finite-precision caveat ("Rank-deficiency classification depends on `qr_tol`...") already covers the reader-facing nuance. The response letter R2 C2 spells the mathematical-vs-finite-precision distinction out explicitly for the reviewer. |
| 3 | §4.3 runtime claim | "fbrglm sits within roughly 2–3× the raw-glmnet cost" — strictly accurate only for `n ∈ {200, 1000}` scenarios. At `n = 2000, p = 50, f = 20` in the published runtime table the median ratio is 4.52×, so the 2–3× claim overstates the verified envelope. | **Body fix (this audit commit).** "within roughly 2–3×" is replaced by "at a median 2.1–4.5×", which is the empirical range of the per-scenario medians 2.06, 2.55, 2.44, 4.52 across the four scenarios in `results/summary/manuscript_runtime_table.md`. Response letter R1 C9 and R2 C7 now cite the same range and enumerate the medians. |

## 3. Other fixes bundled into the audit commits

- **Tag reference in the manuscript body.** The §2.1 install snippet
  (and its surrounding prose) was updated from `softwarex-revision-2`
  to `softwarex-revision-2.1` in the first audit commit. The response
  letter preamble and R2 C8 install snippet were updated
  correspondingly.
- **Cover letter commit SHA.** The cover letter now references the
  final audit commit (the commit this report ships in) and the
  `softwarex-revision-2.1` tag in the compare URL, in place of the
  pre-audit `722d4f0` / `softwarex-revision-2` pair.
- **No change to CRAN release metadata.** The package `Version` in
  `DESCRIPTION` stays at `0.2.0`; this revision is a wording-only
  revision and does not alter the R API or any observable statistical
  behaviour.
- **Render verified.** `rmarkdown::render` on the final Rmd produces
  an 8-page PDF (A4) with 0 Overfull warnings. The baseline `c30e0f9`
  also renders as 8 pages with the same page-6 cutoff mid-§4.3, so the
  7-page body floor is not an audit regression — it is the layout of
  the submission the director has been reviewing.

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

| Tag | Commit | Purpose | Status |
|---|---|---|---|
| `softwarex-initial-v1` | `9223d8d` | Initial submission state | pushed (unchanged) |
| `softwarex-revision-1` | `75a2abf` | First revision state | pushed (unchanged) |
| `softwarex-revision-2` | `722d4f0` | Second revision state at CRAN-accepted tarball | pushed (unchanged, preserved per director's instruction) |
| `v0.2.0` | `722d4f0` | CRAN release tag | pushed (unchanged) |
| `softwarex-revision-2.1` | currently `c6fcaf6` → to be moved to the audit-2 commit this report ships in | Final resubmission state | needs force-update after the audit-2 commit lands and CI passes; subject to user approval because moving a published tag is a destructive git operation |

CI status on each pushed commit so far is green on R-CMD-check and
DockerHub/GHCR. The audit-2 commit will trigger another run of both
workflows; the `softwarex-revision-2.1` tag move happens only after
that CI pass and only with explicit user approval.

## 6. Verdict

- **Is resubmission ready?** Yes, pending the audit-2 commit landing
  on `main`, CI passing on it, and the `softwarex-revision-2.1` tag
  being moved to that commit.
- **Does any item require a new experiment or a statistical spec
  change?** No. All three body fixes are subtract-only wording
  changes (one sentence removed from §5; one clause removed from §2.1;
  "roughly 2–3×" replaced by the empirical "at a median 2.1–4.5×"
  in §4.3). `fbrglm`'s observable behaviour is unchanged.
- **Are the six audit themes all accounted for?** Yes: all six are in
  the status column of §1, with themes 2 and 3 now resolved in the
  body in addition to the response letter.

Resubmission in Editorial Manager can proceed as soon as the audit-2
commit is pushed, CI is green, and the `softwarex-revision-2.1` tag
has been moved (pending user approval) to that commit.
