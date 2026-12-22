# skills

[简体中文](README.zh-CN.md) | English

Practical credit-risk strategy skills and pipelines for analytical coding agents: WOE/IV/PSI, scorecard and feature evaluation, strategy rule mining, and sklearn risk pipelines.

## What is in this repo

| Path | Role | How to run |
|---|---|---|
| [`pi-credit-risk/`](pi-credit-risk/) | Staged pandas + scikit-learn pipeline for third-party data checks, WOE/IV/PSI, KS/AUC, tree / single-variable / combo rule mining, and reject simulation. Skill entry: [`pi-credit-risk/skills/sklearn-pandas-credit-risk/SKILL.md`](pi-credit-risk/skills/sklearn-pandas-credit-risk/SKILL.md). | `python3 scripts/run_pipeline.py --config examples/run_config.example.json --stage all` from `pi-credit-risk/` |
| [`risk-control-credit-strategy/`](risk-control-credit-strategy/) | Limit sizing, risk-based adjustment, post-loan limit changes, vintage, monitoring, champion/challenger, and causal checks. Skill entry: [`risk-control-credit-strategy/SKILL.md`](risk-control-credit-strategy/SKILL.md). | `python3 scripts/analysis_pipeline.py --mode <mode> --input-path <csv>` from `risk-control-credit-strategy/` |
| [`cold-start.md`](cold-start.md) | Cold-start skill (`cold-start-credit-risk`) for books with no local performance labels. Staged Python blocks in the file; default output dir `output/cold_start/`. | Follow the numbered blocks in `cold-start.md` |
| [`sklearn-risk-analysis.md`](sklearn-risk-analysis.md) | Archived single-file notes for the same WOE/IV/PSI and rule-mining work. New runs should use `pi-credit-risk/`. | Reference only |
| [`risk-control-credit-strategy/cold-start.md`](risk-control-credit-strategy/cold-start.md) | Plan-only cold-start notes under the limit-strategy skill. | Read for a launch write-up |

`risk-control-credit-strategy` CLI modes: `base_limit`, `risk_adjustment`, `dynamic_adjustment`, `strategy_tuning`, `vintage_analysis`, `portfolio_monitoring`, `simulation`, `causal_evaluation`, `full_limit_strategy`.

`portfolio_monitoring` needs `--base-period-path`. `simulation` needs `--challenger-config-path`. Bundled CSVs in `examples/` cover the modes that ship sample files; supply your own base-period file for `portfolio_monitoring`.

## Quick start

Python 3.12 with the pinned packages in `pi-credit-risk/requirements.txt` is enough for the commands below. `graphviz` / `dot` is optional: if `dot` is missing, stage 5 still finishes and writes `decision_tree.dot`.

### WOE / IV / PSI and rule mining

The example config points at `examples/sample_input.csv` (2,000 rows) and writes to `/tmp/pi_credit_risk_example`. Run it from `pi-credit-risk/` so the relative CSV paths resolve.

```bash
cd pi-credit-risk
python3 -m pip install -r requirements.txt
python3 scripts/run_pipeline.py --config examples/run_config.example.json --stage all
```

Verified stdout from that command:

```text
=== pi-credit-risk pipeline ===
run_id   : example_run_001
output   : /tmp/pi_credit_risk_example
stages   : ['0', '0.5', '1', '2', '3', '4', '5', '5.1', '5.2', '6', '6.1', '7', '8']

Input rows: 2000  cols: 11
--- Stage 0 ---
  done → artifacts written to /tmp/pi_credit_risk_example
...
--- Stage 5 ---
graphviz png render failed: failed to execute PosixPath('dot'), make sure the Graphviz executables are on your systems' PATH
  done → artifacts written to /tmp/pi_credit_risk_example
...
--- Stage 8 ---
[OK] strategy_summary.md written to: /tmp/pi_credit_risk_example/strategy_summary.md
  done → artifacts written to /tmp/pi_credit_risk_example

Pipeline complete. Artifacts in: /tmp/pi_credit_risk_example
```

`sample_profile.csv` after the run (observable rows only; 199 unlabeled rows are held out of the labeled split):

```text
segment,sample_count,bad_count,bad_rate
ALL,1801,79,0.04386451971127152
oot,232,11,0.04741379310344827
test,314,10,0.03184713375796178
train,1255,58,0.046215139442231074
```

`feature_quality.csv`:

```text
feature,iv,ks,auc
credit_score,1.5122000747167594,0.45171837640077206,0.7884654164145998
debt_ratio,0.12651679120373033,0.20989254746060554,0.5920116382911301
employment_type,0.12455437527741957,0.1763748451588742,0.5885763258721517
income,0.12225930424640788,0.16995073891625623,0.5893181228934405
residence_years,0.07370626508798694,0.21435773341399478,0.5700241984271022
age,0.022407127785832405,0.09039840981764757,0.5364992942125428
loan_amount,0.021016882352064836,0.11459683691988598,0.5336329329069801
```

Train–OOT PSI on this file is `stable` for every scored feature (`psi_table.csv`).

### Limit sizing

```bash
cd risk-control-credit-strategy
python3 -m pip install -r requirements.txt
python3 scripts/analysis_pipeline.py \
  --input-path examples/base_limit_sample.csv \
  --mode base_limit \
  --output-dir /tmp/base_limit_example
```

Verified `base_limit_results.csv`:

```text
customer_id,verified_income,income_haircut,dti_threshold,max_monthly_repayment,available_capacity,tenor_factor,base_limit,affordability_status,floor_eligible,warnings
C001,10000.0,1.0,0.5,5000.0,3000.0,1.0,36000.0,affordable,True,
C002,4000.0,0.5,0.3,1200.0,0.0,1.2,0.0,not_affordable,False,"['low_confidence_income_signal', 'available_capacity_below_zero: existing debt exceeds affordable repayment by 2300.00']"
C003,12000.0,0.8,0.7,8400.0,5400.0,1.2,100000.0,affordable,True,
```

`run_summary.json` for that run: 3 customers, average base limit `45333.33`, median `36000.0`, affordability `{'affordable': 2, 'not_affordable': 1}`. Policy readiness is `partial` because one account has no repayment capacity.

## Tests

```bash
cd pi-credit-risk && python3 -m pytest tests/ -q
# 63 passed

cd ../risk-control-credit-strategy && python3 -m pytest tests/ -q
# 41 passed
```

GitHub Actions runs the same two suites on push and pull request (`.github/workflows/ci.yml`).

## Layout notes

- Skill files use a `.md` suffix. Agent prompts for the staged pipeline live in `pi-credit-risk/prompts/` (`/cr-init`, `/cr-run`, `/cr-status`, `/cr-review`, `/cr-report`).
- Each `pi-credit-risk` run is keyed by `run_id`. Decisions go to `decision_log.csv`; evidence rows go to `confidence_evidence.csv`.
- Limit-strategy runs write `analysis_report.md`, `run_summary.json`, `validation_report.json`, `run_metadata.json`, and `pipeline.log` under the chosen `--output-dir`. Frozen policies sit in `risk-control-credit-strategy/policies/`.

## License

[MIT](LICENSE)
