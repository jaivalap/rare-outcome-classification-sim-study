# Roadmap: building the project one commit at a time

**Realistic total: about 38 hours (plausible range 30-50).** That is an estimate, not a measurement. Typing the code is the fast part. The hours go to understanding each piece well enough to explain it, which is the whole point. At roughly 10 hours a week this is 3-4 weeks.

## How to use this

- The finished project is your **answer key**. Keep it in a separate folder that is *not* inside your git repo.
- For each step: read the theory first, write or adapt the code yourself (ask an AI to explain anything you don't follow), run the check, then commit.
- Every step leaves the repo in a working state: tests pass, scripts run.
- Write commit messages in your own words. The suggested ones are only a starting point.
- "Explain it" is the test of whether you're done with a step. If you can't say it out loud, don't move on yet.
- The finished files hold several steps' worth of code each (for example `metrics.py` is built up across steps 1.2, 2.1, 2.2, 2.3, 4.1 and 5.2). Copy only the functions a step names.

Tick the boxes as you go.

---

## Phase 0: Setup (about 1 h)

- [ ] **0.1 Repo skeleton** (1 h)
  Create the GitHub repo, add the files from this starter folder, make a venv, `pip install -r requirements.txt`, confirm `python -m pytest` runs (it will say "no tests ran").
  Commit: `Initial commit: project skeleton and README stub`
  Explain it: what is a simulation study, and why does knowing the true answer matter?

## Phase 1: Foundations, the binormal model and AUC (about 4 h)

- [ ] **1.1 Binormal data generator** (1.5 h)
  Add: `simstudy/dgp.py` binormal part only (`SQRT2`, `delta_for_auc`, `auc_for_delta`, `binormal_scores`). Write `docs/theory.md` sections 1-2. Add `tests/test_metrics.py` with `test_binormal_auc_formula_by_monte_carlo`.
  Commit: `Add binormal score generator and AUC = Phi(delta/sqrt2) derivation`
  Explain it: why is the AUC the probability that a random case outscores a random non-case?

- [ ] **1.2 Empirical AUC** (1 h)
  Add: `simstudy/metrics.py` with `auc_mann_whitney` only, plus `test_auc_matches_sklearn_with_ties`.
  Commit: `Add rank-based AUC, tested against scikit-learn`
  Explain it: why do ranks give the same answer as comparing every case-non-case pair?

- [ ] **1.3 Performance measures** (1 h)
  Add: `simstudy/performance.py` whole file, `test_performance_measures`, and theory section 6 (Monte Carlo error).
  Commit: `Add bias, empirical SE and coverage with Monte Carlo SEs`
  Explain it: why does a simulation result need its own standard error?

- [ ] **1.4 Plot style** (0.5 h)
  Add: `simstudy/plotting.py`.
  Commit: `Add shared figure style`

## Phase 2: Experiment 1, can you trust a reported AUC and its CI? (about 10.5 h)

- [ ] **2.1 DeLong standard error** (2 h)
  Add to `metrics.py`: `delong_components`, `auc_delong`, `auc_delong_batch`. Tests: `brute_force_auc_and_delong`, `test_fast_delong_matches_brute_force`, `test_batch_delong_matches_single`.
  Commit: `Add DeLong AUC standard error, fast and batched`
  Explain it: what does a "placement value" mean?

- [ ] **2.2 Hanley-McNeil and the exact variance** (2.5 h)
  Add to `metrics.py`: `hanley_mcneil_se`, `binormal_auc_se_exact`. Write theory section 3 (unbiasedness, the variance table, the Q1 and Q2 terms). Test: `test_exact_binormal_se_by_monte_carlo`.
  Commit: `Add Hanley-McNeil SE and exact binormal variance`
  Explain it: why is the Hanley-McNeil variance too big in a 1:9 design?

- [ ] **2.3 Confidence intervals** (1 h)
  Add to `metrics.py`: `wald_ci`, `logit_ci`. Test: `test_logit_ci_stays_inside_unit_interval`.
  Commit: `Add Wald and logit-scale confidence intervals`

- [ ] **2.4 Experiment 1 simulation** (2.5 h)
  Add: `experiments/__init__.py`, `experiments/exp1_auc_bias_coverage.py` without the plotting functions (`simulate`, `add_intervals`, `summarise`, `main`). Run it and inspect the CSVs in `results/`.
  Commit: `Run Experiment 1: AUC bias and CI coverage`
  Explain it: what are the scenarios, and why 2,000 replicates?

- [ ] **2.5 Experiment 1 figures** (1.5 h)
  Add: `plot_coverage`, `plot_se_check`. Look at the figures and write one sentence per panel saying what it shows.
  Commit: `Add Experiment 1 figures`

- [ ] **2.6 Experiment 1 write-up** (1 h)
  Add the Experiment 1 section to `README.md`, using your own numbers from `results/`.
  Commit: `Write up Experiment 1`

## Phase 3: Experiment 2, how many patients does a study need? (about 4.5 h)

- [ ] **3.1 Power formulas and test simulation** (2 h)
  Add: `experiments/exp2_power_sample_size.py` up to `simulate` (`reject`, `formula_power`, `se_hm`, `se_exact`, `formula_n`, `simulate`).
  Commit: `Add power formulas and simulated tests for Experiment 2`
  Explain it: what is type I error, and why must it hold before power means anything?

- [ ] **3.2 Sample-size table, figure, write-up** (2.5 h)
  Add: `cases_needed_from_simulation`, `sample_size_table`, `plot`, `main`, then the README section.
  Commit: `Finish Experiment 2: sample sizes, figure, write-up`

## Phase 4: Experiment 3, prevalence, ROC vs PR (about 5 h)

- [ ] **4.1 Precision-recall metrics** (1.5 h)
  Add to `metrics.py`: `average_precision`, `average_precision_batch`, `ppv_at_sensitivity`. Tests: `test_average_precision_matches_sklearn`, `test_batch_average_precision_matches_single`.
  Commit: `Add average precision and PPV at fixed sensitivity`

- [ ] **4.2 Theory and simulation** (2 h)
  Add: `experiments/exp3_prevalence_roc_vs_pr.py` up to `summarise`, plus theory section 4 (Bayes' theorem and PPV).
  Commit: `Run Experiment 3: prevalence and metric behaviour`
  Explain it: why can't the ROC curve depend on prevalence but precision must?

- [ ] **4.3 Figures and write-up** (1.5 h)
  Add: `plot_curves`, `plot_metrics`, `main`, then the README section.
  Commit: `Finish Experiment 3: figures and write-up`

## Phase 5: Experiment 4, do imbalance fixes help or hurt? (about 10.5 h)

- [ ] **5.1 Logistic risk model generator** (1.5 h)
  Add to `dgp.py`: `exchangeable_cov`, `intercept_for_prevalence`, `logistic_population`. Test: `test_intercept_hits_target_prevalence`.
  Commit: `Add logistic risk model with target prevalence`

- [ ] **5.2 Logistic regression and calibration** (2 h)
  Add: `simstudy/models.py` with `LogisticNR` only; `_log_lik`, `_newton_logistic`, `calibration_intercept_slope`, `brier_score` in `metrics.py`. Tests: `test_newton_logistic_matches_sklearn`, `test_calibration_of_true_risk_is_perfect`.
  Commit: `Add Newton-Raphson logistic regression and calibration metrics`
  Explain it: what do calibration intercept and slope each tell you?

- [ ] **5.3 Imbalance corrections and the theory** (1.5 h)
  Add to `models.py`: `balanced_weights`, `random_undersample`, `smote`. Test: `test_smote_balances_and_interpolates`. Write theory section 5 (reweighting shifts only the intercept).
  Commit: `Add class weights, undersampling and SMOTE; derive the intercept shift`
  Explain it: why does reweighting multiply every predicted odds by n0/n1?

- [ ] **5.4 Experiment 4 simulation** (3 h)
  Add: `experiments/exp4_imbalance_calibration.py` up to `summarise` (`one_replicate`, `simulate`, parallel runs, gradient boosting). Run `--quick` first, then the full run (about 5 minutes).
  Commit: `Run Experiment 4: imbalance corrections and calibration`

- [ ] **5.5 Figures and write-up** (2.5 h)
  Add: `plot_summary`, `plot_calibration`, `main`, then the README section and theory-check table.
  Commit: `Finish Experiment 4: figures and write-up`

## Phase 6: Wrap-up (about 2.5 h)

- [ ] **6.1 One-command run and top-level README** (1.5 h)
  Add: `run_all.py`, the Key findings and ADEMP table in `README.md`, and the Limitations section.
  Commit: `Add run_all.py and finish README`

- [ ] **6.2 Clean-room check** (1 h)
  Clone the repo into a new folder, make a fresh venv, run the tests and `python run_all.py --quick`. Check that every number in the README matches `results/`.
  Commit: `Fix anything the clean-room run found`

---

## Optional extras, once the core is done

- GitHub Actions workflow that runs `pytest` on every push (about 1 h).
- Add a bootstrap CI as a fourth method in Experiment 1 (about 3 h).
- Port Experiment 1 to R with `pROC` and compare results (about 4 h).

## Hours at a glance

| Phase | Hours |
|---|---|
| 0 Setup | 1.0 |
| 1 Foundations | 4.0 |
| 2 Experiment 1 | 10.5 |
| 3 Experiment 2 | 4.5 |
| 4 Experiment 3 | 5.0 |
| 5 Experiment 4 | 10.5 |
| 6 Wrap-up | 2.5 |
| **Total** | **38.0** |
