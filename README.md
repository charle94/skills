# skills

信贷风控策略技能集合。本仓库为 agent 提供一组**可执行、可追溯**的信贷风控技能，覆盖冷启动、
额度策略、三方数据评估与规则挖掘。

## 技能索引（用户意图 → 选哪个技能 → 入口 → 产出）

| 用户意图 | 技能（`name`） | 位置 | 入口（How） | 产出目录 |
|---|---|---|---|---|
| 9 大风控策略模式（额度测算、风险化调整、贷后动态额度、策略调优、vintage、组合监控、上线前模拟、版本化/回滚、因果评估） | `risk-control-credit-strategy` | `risk-control-credit-strategy/SKILL.md` | `python3 scripts/analysis_pipeline.py --mode <mode>` | `analysis_output/` |
| 无历史表现样本的**可执行**冷启动（专家规则 + 三方评估 + 灰度迭代） | `cold-start-credit-risk` | `cold-start.md`（仓库根） | 按文档分阶段 Python 代码块顺序执行 | `output/cold_start/` |
| 三方数据准入评估、WOE/IV/PSI、规则挖掘与模拟（**工程化确定性版**，推荐） | `sklearn-pandas-credit-risk` | `pi-credit-risk/skills/sklearn-pandas-credit-risk/SKILL.md` | prompt `/cr-init` → `/cr-run` → `/cr-review` → `/cr-report` | `runs/<run_id>/` |
| 同上场景的**原始单文件方法论参考**（已归档，新任务勿用） | `sklearn-risk-analysis-legacy` | `sklearn-risk-analysis.md`（仓库根） | 按文档分阶段 Python 代码块（无 CLI） | 自选输出目录 |

### 路由消歧

- **冷启动**有两处：仓库根 `cold-start-credit-risk` 是**可独立运行、产出工件**的技能；
  `risk-control-credit-strategy` 内的 `cold-start.md` 是该主技能下**仅出方案、不跑脚本**的子模块。
  需要可执行产物用前者，只需策略论述用后者。
- **三方数据评估/规则挖掘**有两处：优先使用工程化的 `pi-credit-risk`（`sklearn-pandas-credit-risk`）；
  根目录 `sklearn-risk-analysis-legacy` 已归档，仅作方法论参考。

## 仓库约定

- **技能描述（`description`）统一为 5 段式**，便于 agent 路由与人工评审：
  1. 触发（Use when）：3–6 个用户意图关键词/问句；
  2. 能力（What）：一句话说明产出的分析类型；
  3. 入口（How）：唯一可执行入口命令或 prompt；
  4. 产出（Output）：固定落盘目录 + 关键产物文件名；
  5. 追溯（Trace）：稳定 ID 方案（`run_id` / `feature_id` / `rule_id` / `evidence_id`）与决策日志位置。
- **布局**：每个技能为「一文件夹 + `SKILL.md`」或仓库根的「单个 `.md` 技能文件」；技能文件一律使用
  `.md` 后缀，避免被识别为脚本。
- **语言**：触发词与描述以中文为主、保留关键英文术语（如 WOE/IV/PSI、champion-vs-challenger），
  与各技能正文术语一致。
- **可追溯**：所有技能均要求稳定 ID + `decision_log.csv` 决策日志，结论必须可回溯到证据。
