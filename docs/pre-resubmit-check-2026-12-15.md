# Pre-resubmission audit report — SoftwareX revision 2 (SOFTX-D-26-00949R1)

Audit dates: 2026-12-15 (first pass) and 2026-12-16 (second-round work).
Pre-audit `main` HEAD on 2026-12-15: `c30e0f9`
First audit commit (wording for §5 only): `c6fcaf6`
Second audit commit (wording for §2.1 + §4.3 + §5): `c5a28b0`
Third audit commit (full second-round work): the commit this report ships in
Companion repo pre-audit HEAD: `85f14a7`
Companion repo post-audit HEAD: `7a6fe87`

This note records the pre-resubmission audit for the SoftwareX
second-round review (SOFTX-D-26-00949R1). It is written without quoting
any reviewer text verbatim and without confidential material from the
editorial correspondence, so it can be shared with third-party
assistants for a second opinion.

Important correction to the earlier version of this report: the first
two audit commits (`c6fcaf6`, `c5a28b0`) were written under the
mistaken assumption that only the first-round review was being revised
for. The second-round reviewer actually raised six distinct remaining
issues on 2026-12-14, and the response letter in `paper/revise/` was
still structured as a first-round response at that point. This commit
adds the actual second-round work (new benchmark script, environment
metadata, re-run runtime measurements with IQR/SD, response-letter
restructuring, SPC reference, body §4.3 numbers aligned with the new
measurement, response-letter overclaim at Reviewer 2 Comment 2
intercept sub-answer fixed).

## 1. Second-round reviewer's six comments and where they are answered

| # | Reviewer item (one-line summary) | Body | Response letter | Companion-repo evidence |
|---|---|---|---|---|
| 1 | Consolidated coefficient-level, fitted-value-level, and prediction-level comparison across the eight families | §4.2 adds "at the coefficient, fitted-value, and held-out prediction level simultaneously" plus pointer to `families_full.csv` | New "Response to Second-Round Comments" § Comment 1 | `scripts/15_benchmark_families_full.R` (new), `results/raw/families_full_raw.csv`, `results/summary/families_full.csv` (24 cells, all `max_abs_diff_vs_glmnet = 0`) |
| 2 | Hardware specifications, R / package versions, median + IQR / mean + SD, scope limitation | §4.3 now names the Intel Xeon Gold 6226R host, cites `runtime_small_full.md` + `environment_metadata.yaml` by path, states "across four tested configurations" and "the overhead was not measured beyond these configurations" | § Comment 2 with summary table (median ± IQR) | Re-run `11_benchmark_runtime_small.R` output in `results/raw/runtime_small_raw.csv` + `results/summary/runtime_small_full.{csv,md}` + `environment_metadata.yaml` + `pkg_versions.csv` + `session_info.txt` |
| 3 | Finite-precision vs mathematical rank distinction; no unconditional equivalence with `stats::glm.fit()` | §2.1 body carries only the mathematical rank-equivalence identity (the `stats::glm.fit`-match claim was removed in `c5a28b0`); §4.3 keeps the finite-precision caveat | § Comment 3 explains the distinction; the Reviewer 2 Comment 2 "Intercept" sub-answer was rewritten to remove the residual "deficiency set is identical to what `glm.fit` reports" overclaim | n/a (wording-only) |
| 4 | Supplementary-materials accessibility, 0.347 implication explanation, "glmnet-reproduction ≠ statistical stability" | §2.1 states "under `rank_policy = "drop"` the penalised optimisation problem is altered…" | § Comment 4 adds the "reproducing raw `glmnet`'s numerical output does not, by itself, establish improved stability or predictive performance" clarification, with 0.347 discussion | `results/summary/rho_sweep.csv`, `results/summary/pgtn.csv` (preserved as of commit `85f14a7`) |
| 5 | Cross-reference of package release, revision-specific source, companion repo so readers can identify materials | Install snippet at §2.1 points at tag `softwarex-revision-2.1` | § Comment 5 ships a dedicated table (CRAN 0.2.0 / tag / commit / Zenodo DOI × 2 / companion tag `7a6fe87`) | tag `softwarex-revision-2.1` → audit-3 commit, companion tag + commit |
| 6 | Brief discussion of GLMs in statistical process control | §4.3 ends with a one-sentence SPC mention citing Montgomery 2020 | § Comment 6 explains the reference choice | new `montgomery2020spc` entry in `paper/references.bib` |

## 2. New / moved artifacts in this commit (fbrglm repo)

- `paper/fbrglm-softwarex.Rmd` — §4.2 adds a 3-layer parity clause + pointer to `families_full.csv`; §4.3 is rewritten with explicit hardware + files + range (median 1.6–3.5×) and gains a final SPC-mention sentence; §5 and install snippet unchanged.
- `paper/references.bib` — adds `montgomery2020spc`.
- `paper/revise/response-letter.md` (gitignored) — restructured so the second-round review is addressed in its own new section placed before the first-round responses. Preamble updated to reflect a second-round context. Reviewer 2 Comment 2 "Intercept" sub-answer rewritten.
- `paper/revise/cover-letter.md` (gitignored) — commit SHA updated to the audit-3 HEAD; compare URL points at `softwarex-revision-2.1`.
- `docs/pre-resubmit-check-2026-12-15.md` — this report, rewritten.

## 3. New artifacts in the companion repo (commit `7a6fe87`)

- `scripts/15_benchmark_families_full.R` — new benchmark script for second-round Comment 1.
- `results/raw/families_full_raw.csv` and `results/summary/families_full.csv` — 24 rows, every cell `max_abs_diff_vs_glmnet = 0`.
- `results/raw/runtime_small_raw.csv` — re-run of `11_benchmark_runtime_small.R` on Xeon Gold 6226R host.
- `results/summary/manuscript_runtime_table.{csv,md}` — regenerated from the new raw via `30_make_manuscript_tables.R`. The previous commit (`85f14a7`) had this table stale vs the raw CSV in the same tree (reported 2.95× max for `n2000_p50_f20` while the raw CSV implied 4.52×; the re-run on this hardware gives 3.48×).
- `results/summary/runtime_small_full.{csv,md}` — new summary with per-cell median, mean, SD, IQR, 25 %/75 % quantiles, ratio to raw glmnet.
- `results/summary/environment_metadata.yaml`, `results/summary/pkg_versions.csv`, `results/summary/session_info.txt` — environment capture for the runtime benchmarks.

## 4. Submission file inventory (unchanged file list, new contents)

| File | Format | Purpose |
|---|---|---|
| `paper/fbrglm-softwarex.pdf` | PDF (A4) | Revised Manuscript (second round) |
| `paper/revise/response-letter.pdf` | PDF | Response to Reviewer, with new Second-Round section |
| `paper/revise/cover-letter.pdf` | PDF | Cover Letter |
| `paper/revise/fbrglm-softwarex-diff.pdf` | PDF (A4) | Tracked changes via latexdiff against `softwarex-initial-v1` |
| Figure 1 | PNG | Carry-over, unchanged |

Data availability statement for Editorial Manager "Other" field
(174 characters, unchanged):

> No primary data were collected. Examples use public datasets
> `MASS::birthwt` and `survival::lung`. `fbrglm` is on CRAN;
> replication code: `github.com/dsc-chiba-u/fbrglm-experiments`.

## 5. Git state

| Tag | Commit | Purpose | Status |
|---|---|---|---|
| `softwarex-initial-v1` | `9223d8d` | Initial submission state | pushed (unchanged) |
| `softwarex-revision-1` | `75a2abf` | First revision state | pushed (unchanged) |
| `softwarex-revision-2` | `722d4f0` | Second revision state at CRAN-accepted tarball | pushed (unchanged, preserved per director) |
| `v0.2.0` | `722d4f0` | CRAN release tag | pushed (unchanged) |
| `softwarex-revision-2.1` | audit-3 commit HEAD (will be force-moved from `c5a28b0`) | Final second-round resubmission state | needs force-update after the audit-3 commit lands and CI passes; subject to user approval |

Companion repo: commit `7a6fe87` on `main`, pushed 2026-12-16.
Zenodo DOIs: `10.5281/zenodo.21015223` (fbrglm), `10.5281/zenodo.21016035` (fbrglm-experiments).

## 6. Verdict

- **Is resubmission ready?** Yes, pending: (a) the audit-3 commit landing on `main`, (b) CI passing on it, (c) `softwarex-revision-2.1` tag being moved to that commit.
- **Are the six second-round items each substantively addressed?** Yes, see the table in §1 above; each row cites the exact body line, response-letter section, and companion-repo artifact.
- **Was any statistical specification changed?** No. The `fbrglm` package code is unchanged; only one new companion-repo script was added (`15_benchmark_families_full.R`) and existing scripts were re-run on the known host. `rank_policy = "drop"` default and all supported families and their behaviour remain as in v0.2.0.
- **Is the previous audit's "all six themes resolved" claim retracted?** Yes. The 2026-12-15 version of this report was written under the mistaken assumption that only the first-round review was being revised for; this commit's second-round work (new benchmark, hardware-pinned runtime measurements, response letter restructuring, SPC mention, R2 C2 intercept sub-answer rewrite) is what actually closes the six items the second-round reviewer raised.
