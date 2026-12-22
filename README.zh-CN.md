# skills

简体中文 | [English](README.md)

给分析向 coding agent 用的信贷风控策略技能和流水线：WOE/IV/PSI、评分卡与特征评估、策略规则挖掘，以及 sklearn 风险流水线。

## 仓库里有什么

| 路径 | 作用 | 怎么跑 |
|---|---|---|
| [`pi-credit-risk/`](pi-credit-risk/) | 分阶段的 pandas + scikit-learn 流水线：三方数据检查、WOE/IV/PSI、KS/AUC、决策树 / 单变量 / 组合规则挖掘、拒绝模拟。技能入口：[`pi-credit-risk/skills/sklearn-pandas-credit-risk/SKILL.md`](pi-credit-risk/skills/sklearn-pandas-credit-risk/SKILL.md)。 | 在 `pi-credit-risk/` 下执行 `python3 scripts/run_pipeline.py --config examples/run_config.example.json --stage all` |
| [`risk-control-credit-strategy/`](risk-control-credit-strategy/) | 额度测算、风险调整、贷后额度变动、vintage、监控、champion/challenger、因果评估。技能入口：[`risk-control-credit-strategy/SKILL.md`](risk-control-credit-strategy/SKILL.md)。 | 在 `risk-control-credit-strategy/` 下执行 `python3 scripts/analysis_pipeline.py --mode <mode> --input-path <csv>` |
| [`cold-start.md`](cold-start.md) | 无本地表现标签时的冷启动技能（`cold-start-credit-risk`）。按文件里的分阶段 Python 代码块执行，默认输出目录 `output/cold_start/`。 | 按 `cold-start.md` 中的编号代码块执行 |
| [`sklearn-risk-analysis.md`](sklearn-risk-analysis.md) | 同一套 WOE/IV/PSI 与规则挖掘的单文件旧稿，已归档。新任务用 `pi-credit-risk/`。 | 只作参考 |
| [`risk-control-credit-strategy/cold-start.md`](risk-control-credit-strategy/cold-start.md) | 额度策略技能下的冷启动方案说明。 | 需要上线方案时阅读 |

`risk-control-credit-strategy` 的 CLI mode：`base_limit`、`risk_adjustment`、`dynamic_adjustment`、`strategy_tuning`、`vintage_analysis`、`portfolio_monitoring`、`simulation`、`causal_evaluation`、`full_limit_strategy`。

`portfolio_monitoring` 需要 `--base-period-path`。`simulation` 需要 `--challenger-config-path`。`examples/` 里带样例文件的 mode 可以直接用仓库 CSV；`portfolio_monitoring` 需要自备基期文件。

## 快速开始

下面命令在 Python 3.12、并安装 `pi-credit-risk/requirements.txt` 中的固定版本后即可跑通。`graphviz` / `dot` 可选：没有 `dot` 时，第 5 阶段仍会结束，并写出 `decision_tree.dot`。

### WOE / IV / PSI 与规则挖掘

示例配置读取 `examples/sample_input.csv`（2,000 行），结果写到 `/tmp/pi_credit_risk_example`。相对路径按 `pi-credit-risk/` 解析，所以要在该目录执行。

```bash
cd pi-credit-risk
python3 -m pip install -r requirements.txt
python3 scripts/run_pipeline.py --config examples/run_config.example.json --stage all
```

上述命令的实测 stdout：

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

跑完后的 `sample_profile.csv`（只统计有标签样本；199 行无标签记录不进入 train/test/oot 切分）：

```text
segment,sample_count,bad_count,bad_rate
ALL,1801,79,0.04386451971127152
oot,232,11,0.04741379310344827
test,314,10,0.03184713375796178
train,1255,58,0.046215139442231074
```

`feature_quality.csv`：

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

这份样本上，各评分特征的 train–OOT PSI 在 `psi_table.csv` 里都是 `stable`。

### 额度测算

```bash
cd risk-control-credit-strategy
python3 -m pip install -r requirements.txt
python3 scripts/analysis_pipeline.py \
  --input-path examples/base_limit_sample.csv \
  --mode base_limit \
  --output-dir /tmp/base_limit_example
```

实测 `base_limit_results.csv`：

```text
customer_id,verified_income,income_haircut,dti_threshold,max_monthly_repayment,available_capacity,tenor_factor,base_limit,affordability_status,floor_eligible,warnings
C001,10000.0,1.0,0.5,5000.0,3000.0,1.0,36000.0,affordable,True,
C002,4000.0,0.5,0.3,1200.0,0.0,1.2,0.0,not_affordable,False,"['low_confidence_income_signal', 'available_capacity_below_zero: existing debt exceeds affordable repayment by 2300.00']"
C003,12000.0,0.8,0.7,8400.0,5400.0,1.2,100000.0,affordable,True,
```

该次运行的 `run_summary.json`：3 个客户，平均基础额度 `45333.33`，中位数 `36000.0`，可负担分布 `{'affordable': 2, 'not_affordable': 1}`。因为有一个账户没有还款能力，policy readiness 为 `partial`。

## 测试

```bash
cd pi-credit-risk && python3 -m pytest tests/ -q
# 63 passed

cd ../risk-control-credit-strategy && python3 -m pytest tests/ -q
# 41 passed
```

GitHub Actions 在 push 和 pull request 时跑同样两套测试（`.github/workflows/ci.yml`）。

## 布局说明

- 技能文件一律用 `.md` 后缀。分阶段流水线的 agent prompt 在 `pi-credit-risk/prompts/`（`/cr-init`、`/cr-run`、`/cr-status`、`/cr-review`、`/cr-report`）。
- 每次 `pi-credit-risk` 运行用 `run_id` 标识。决策写入 `decision_log.csv`，证据行写入 `confidence_evidence.csv`。
- 额度策略运行会在指定的 `--output-dir` 下写出 `analysis_report.md`、`run_summary.json`、`validation_report.json`、`run_metadata.json`、`pipeline.log`。冻结策略放在 `risk-control-credit-strategy/policies/`。

## 许可证

[MIT](LICENSE)
