---
name: sklearn-risk-analysis-legacy
description: >-
  [DEPRECATED — superseded by the pi-credit-risk package; kept as methodology reference only].
  Use when: a user explicitly wants the original single-file methodology for credit-risk third-party
  data admission, variable validity (WOE/IV/KS/AUC), cross-period stability (PSI), decision-tree and
  single/combined rule mining, or reject/review/reduce-limit rule simulation, AND does not need the
  enforced staged pipeline. What it does: toad-free pandas+numpy+scikit-learn(+graphviz) evaluation and
  rule-mining playbook with embedded reference code blocks. How: follow the staged Python blocks in this
  document in order, or call the run_pipeline orchestrator. Output: per-stage CSV/JSON/Markdown under your chosen
  output dir, ending in strategy_summary.md + confidence_evidence.csv. Trace: stable feature_id / bin_id /
  rule_id / strategy_id linked via confidence_evidence.csv (evidence_id) and decision_log.csv.
  For new work prefer pi-credit-risk (skills/sklearn-pandas-credit-risk).
allowed-tools: Bash(python3:*) Bash(python:*) Bash(pip:*) Bash(pip3:*)
---

# Pandas + Sklearn 信贷三方数据评估与规则挖掘平替方案

> **⚠️ 已归档（DEPRECATED）**：新任务请使用 **`pi-credit-risk`** 包（`pi-credit-risk/skills/sklearn-pandas-credit-risk`）；本文件仅作为算法与方法论参考保留。

## 目标与适用任务

按信贷风控流程完成三方数据评估、规则挖掘、规则制定、规则模拟和可追溯交付：结论必须附带样本口径、变量/规则证据、跨期稳定性、业务解释、置信等级和决策日志。适用于三方数据准入评估、变量有效性分析（WOE/IV/KS/AUC/PSI）、特征筛选与分箱、单变量/组合规则挖掘、拒绝/审核/降额策略模拟、上线前评审材料生成。本 skill 是 `toad-credit-risk` 的 pandas + scikit-learn 平替版本，约束条件与交付要求与 toad 版本保持一致。

## sklearn/pandas 环境约束

只依赖 `pandas`、`numpy`、`scikit-learn`，可选 `graphviz` 生成决策树图片；不得依赖 toad。

```bash
python3 - <<'PY'
import sys
print('python', sys.version)
for name in ['pandas', 'numpy', 'sklearn', 'graphviz']:
    try:
        module = __import__(name)
        print(name, getattr(module, '__version__', 'unknown'))
    except Exception as exc:
        print(name, 'IMPORT_FAILED', exc)
PY
```

如 `graphviz` Python 包或系统 `dot` 命令不可用，仍必须输出 `.dot` 文件，并在报告中说明 PNG 渲染失败原因。

## 输入口径

执行前必须在代码或报告中固化这些口径：

- `target`：二分类坏样本标签，通常 `1=bad/default/overdue`，`0=good`。
- `id_col`：客户、申请或订单唯一标识，只用于去重与排查，不进入建模。
- `time_col`：申请月、放款月或观察窗口，用于 train/test/OOT、PSI 和按月模拟。
- `exclude_cols`：目标、ID、时间、贷后字段、结果字段、人工审批结论、明显泄露字段。
- `feature_cols`：三方征信、设备、运营商、多头、黑名单、行为画像、司法风险等候选字段。
- `sample_split`：必须通过 `split_samples` 固化为 `sample_type` 列，取值 `train`、`test`、`oot`；没有时间列时用固定随机种子的分层随机切分替代并说明限制。

## 总体执行框架

按以下阶段执行，每阶段都要产出 CSV/JSON/Markdown 文件，并把阶段判断写入 `decision_log.csv`。

| 阶段 | 目标 | 主要 sklearn/pandas/API | 核心产出 | 进入下一阶段条件 |
|---|---|---|---|---|
| 0. 口径与环境 | 固化样本、字段、版本、train/test/OOT 划分 | 环境检查、`split_samples` | `run_config.json`, `environment.json`, `sample_profile.csv`, `sample_split_log.csv` | 目标字段二分类，版本可运行，`sample_type` 已固化 |
| 0.5 字段可得性与泄露审计 | 排除贷后、结果、人工审批、不可稳定获取字段 | pandas 字段字典审计 | `field_audit.csv`, `leakage_audit.csv` | 字段可得时间早于审批决策，泄露风险可控 |
| 1. 数据质量 | 判断字段可用性 | pandas describe/value_counts | `data_quality.csv`, `outlier_summary.csv`, `feature_drop_reason.csv` | 覆盖率、唯一值、异常值可解释 |
| 2. 分箱与 WOE/IV | 建立可解释风险区间并计算 IV | pandas qcut/cut/groupby, WOE/IV | `bin_detail.csv`, `bin_rules.json`, `woe_rules.json`, `monotonicity_check.csv`, `bin_merge_log.csv` | 分箱样本充足、可复用，WOE/IV 有证据 |
| 3. PSI 与稳定性 | 评估 train/test/OOT 分箱分布漂移 | 分箱分布 PSI | `psi_table.csv`, `bin_psi_detail.csv` | train/test/OOT 漂移可解释，不稳定变量已剔除或注明 |
| 4. KS/AUC 变量有效性 | 评估变量区分能力 | sklearn metrics | `feature_quality.csv`, `feature_correlation.csv` | IV/KS/AUC 有证据，排除泄露和冗余 |
| 5. 决策树规则挖掘 | 使用决策树生成候选多变量组合规则 | `DecisionTreeClassifier`, `graphviz` | `decision_tree_rules.csv`, `decision_tree.png`, `rule_overlap_matrix.csv` | 节点正负样本、触碰率、坏比例、lift、规则路径清晰 |
| 5.1 单变量规则挖掘与评估 | 从分箱切点提取单变量候选规则，跨集评估稳定性 | `bin_detail` + `build_bin_masks` | `single_rule_candidates.csv`, `single_var_rule_eval.csv` | 每条规则命中率/坏样本数/lift 达标，train/test/OOT lift 方向一致 |
| 5.2 多规则组合挖掘 | 枚举候选规则 OR 组合，筛选帕累托最优组合 | `itertools.combinations` + pandas mask | `rule_combination_candidates.csv` | 联合命中率/通过坏账率在业务约束范围内 |
| 6. 策略制定与模拟 | 选择动作、阈值并评估业务影响 | 业务约束 + pandas mask | `strategy_rules.csv`, `strategy_comparison.csv`, `rule_simulation.csv`, `rule_simulation_full.csv`, `strategy_level_simulation.csv`, `monthly_rule_simulation.csv`, `segment_rule_simulation.csv` | train/test/OOT 表现一致或差异有解释，全量样本通过率与拒绝影响有评估 |
| 6.1 瀑布流评估 | 按优先级顺序叠加规则，评估每步增量效果与跨期稳定性 | 累积 OR mask + `waterfall_cross_set` + `build_waterfall_simulation_full_population` | `waterfall_simulation.csv`, `waterfall_comparison.csv`, `waterfall_simulation_full.csv` | 每步增量 lift/命中率与 train/OOT 方向一致，全量样本累积拒绝率与通过坏率有评估 |
| 7. 总结评审 | 可追溯结论 | 证据汇总 | `strategy_summary.md`, `confidence_evidence.csv` | 每条结论可追溯到数据和规则证据，train/test/oot 三列值均填写 |
| 8. 上线监控 | 固化灰度与监控阈值 | 指标阈值表 | `monitoring_plan.csv` | 命中率、坏账率、PSI、覆盖率、拒绝率监控口径明确 |

## 置信与可追溯要求

每个变量、规则和策略都必须有唯一 ID：`feature_id`、`bin_id`、`rule_id`、`strategy_id`。所有报告通过这些 ID 串联，禁止只在文字里描述。

置信等级按以下口径给出：

- `HIGH`：样本占比足够、坏样本数足够、train/test/OOT 坏账率方向一致、PSI 可接受、业务解释清晰、无泄露。
- `MEDIUM`：效果明显但存在样本偏小、跨期轻微波动或业务解释需复核，只能建议审核/观察或小流量验证。
- `LOW`：样本不足、跨期不稳定、解释弱、疑似泄露或只在单期有效，不建议上线强规则。

每条结论必须落到 `confidence_evidence.csv`：

```text
evidence_id,object_type,object_id,metric_name,train_value,test_value,oot_value,threshold,pass_flag,confidence,reason,source_file
```

每个关键动作必须落到 `decision_log.csv`：

```text
timestamp,stage,object_id,decision,reason,input_files,output_files,operator_note
```

## 核心代码模板

以下代码是 agent 写正式脚本时的骨架。可按任务裁剪，但不能删除字段口径、证据、模拟和日志能力；代码实现必须使用 pandas + sklearn 平替，不得引入 toad。

```python
# -*- coding: utf-8 -*-
from __future__ import print_function

import json
import os
from datetime import datetime

import numpy as np
import pandas as pd
from sklearn.metrics import roc_auc_score, roc_curve
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OrdinalEncoder
from sklearn.tree import DecisionTreeClassifier, _tree


EPSILON = 1e-10
PSI_STABLE_THRESHOLD = 0.1
PSI_WATCH_THRESHOLD = 0.25


def ensure_dir(path):
    if not os.path.exists(path):
        os.makedirs(path)


def save_json(obj, path):
    with open(path, 'w', encoding='utf-8') as f:
        json.dump(obj, f, ensure_ascii=False, indent=2, sort_keys=True)


def safe_rate(num, den):
    return float(num) / float(den) if den else 0.0


def now_text():
    return datetime.now().strftime('%Y-%m-%d %H:%M:%S')


def log_decision(log_path, stage, object_id, decision, reason, input_files='', output_files='', operator_note=''):
    """Append one decision row to decision_log.csv (create if not exists)."""
    row = pd.DataFrame([{
        'timestamp': now_text(),
        'stage': stage,
        'object_id': str(object_id),
        'decision': decision,
        'reason': reason,
        'input_files': input_files,
        'output_files': output_files,
        'operator_note': operator_note,
    }])
    write_header = not os.path.exists(log_path)
    row.to_csv(log_path, mode='a', index=False, header=write_header, encoding='utf-8')
```

## 阶段 0：样本口径

样本必须明确区分：

- **可观测样本**（`target` 非空）：变量评估、WOE/IV、KS/AUC、PSI、决策树挖掘、单/组合规则评估全部基于这部分样本。
- **不可观测样本**（`target` 为空，例如历史被拒客户）：不进入变量建模与规则挖掘，但**必须进入阶段 6 全量规则模拟**（见 `simulate_rule_full_population`），用于估算真实通过率与拒绝影响。

所有后续分析必须优先通过 `sample_type` 引用样本集：分箱规则、WOE/IV、变量质量和规则树以 `train` 为基准，PSI 对比 `train/test/oot`，策略模拟分别输出各样本集表现。`sample_type` 仅在可观测样本上分配 `train/test/oot`。若输入缺少 `sample_type`，只能用 `get_sample` 明确降级为全量 train，并在 `decision_log.csv` 记录风险。

```python
def split_observable_sample(df, target):
    """Split df into (observable, rejected) by whether target is null.

    Variable evaluation, WOE/IV, KS/AUC, PSI and decision-tree mining run on
    the observable frame. Rule simulation must additionally feed the full
    frame (observable + rejected) into simulate_rule_full_population so that
    pass-through and reject-inference effects are captured.
    """
    observable = df[df[target].notna()].copy()
    rejected = df[df[target].isna()].copy()
    return observable, rejected


def validate_binary_target(df, target):
    """Validate that observable target is binary 0/1. Null rows are treated as rejected/unobservable and skipped here."""
    values = sorted(pd.Series(df[target]).dropna().unique().tolist())
    if values != [0, 1]:
        raise ValueError('target must be binary 0/1 on observable rows, got: %s' % values)


def sample_profile(df, target, time_col=None, sample_type_col='sample_type'):
    rows = [{'segment': 'ALL', 'sample_count': len(df), 'bad_count': int(df[target].sum()), 'bad_rate': float(df[target].mean())}]
    if sample_type_col in df.columns:
        for sample_type, group in df.groupby(sample_type_col):
            rows.append({'segment': str(sample_type), 'sample_count': len(group), 'bad_count': int(group[target].sum()), 'bad_rate': float(group[target].mean())})
    if time_col:
        for period, group in df.groupby(time_col):
            rows.append({'segment': str(period), 'sample_count': len(group), 'bad_count': int(group[target].sum()), 'bad_rate': float(group[target].mean())})
    return pd.DataFrame(rows)


def split_samples(df, target, time_col=None, oot_months=3, test_ratio=0.2, oot_ratio=0.1, random_state=42, sample_type_col='sample_type'):
    """Split observable rows into train/test/oot. Call only on the observable
    frame (target not null); rejected rows are not modeled and have no
    sample_type. Caller is responsible for filtering with split_observable_sample first.
    """
    if df[target].isna().any():
        raise ValueError('split_samples requires non-null target; call split_observable_sample first.')
    result = df.copy()
    log_rows = []
    if time_col and time_col in result.columns:
        periods = sorted(pd.Series(result[time_col]).dropna().unique().tolist())
        if len(periods) > oot_months:
            oot_periods = set(periods[-oot_months:])
            base_idx = result.index[~result[time_col].isin(oot_periods)]
            oot_idx = result.index[result[time_col].isin(oot_periods)]
            ordered_base = result.loc[base_idx].sort_values(time_col)
            test_size = int(round(len(ordered_base) * test_ratio))
            test_idx = ordered_base.index[-test_size:] if test_size else []
            train_idx = ordered_base.index.difference(test_idx)
            method = 'time_oot_time_test'
        else:
            train_idx, test_idx, oot_idx = stratified_random_split(result, target, test_ratio, oot_ratio, random_state)
            method = 'fallback_stratified_random_insufficient_periods'
    else:
        train_idx, test_idx, oot_idx = stratified_random_split(result, target, test_ratio, oot_ratio, random_state)
        method = 'stratified_random_no_time_col'
    result[sample_type_col] = 'train'
    result.loc[test_idx, sample_type_col] = 'test'
    result.loc[oot_idx, sample_type_col] = 'oot'
    for sample_type, group in result.groupby(sample_type_col):
        log_rows.append({'sample_type': sample_type, 'sample_count': len(group), 'sample_rate': safe_rate(len(group), len(result)), 'bad_count': int(group[target].sum()), 'bad_rate': float(group[target].mean()), 'split_method': method, 'random_state': random_state})
    return result, pd.DataFrame(log_rows)


def stratified_random_split(df, target, test_ratio=0.2, oot_ratio=0.1, random_state=42):
    rest_idx, test_idx = train_test_split(df.index, test_size=test_ratio, stratify=df[target], random_state=random_state)
    rest = df.loc[rest_idx]
    relative_oot_ratio = safe_rate(oot_ratio, 1.0 - test_ratio)
    train_idx, oot_idx = train_test_split(rest.index, test_size=relative_oot_ratio, stratify=rest[target], random_state=random_state)
    return train_idx, test_idx, oot_idx


def get_sample(df, sample_type_col='sample_type', label='train'):
    if sample_type_col not in df.columns:
        print('WARNING: %s missing; using all rows as train, risk accepted by operator' % sample_type_col)
        return df.copy()
    return df[df[sample_type_col] == label].copy()


def infer_feature_cols(df, target, id_col=None, time_col=None, exclude_cols=None):
    excluded = set(exclude_cols or [])
    excluded.add(target)
    if id_col:
        excluded.add(id_col)
    if time_col:
        excluded.add(time_col)
    return [c for c in df.columns if c not in excluded]
```

阶段 0.5 必须做字段可得性与泄露审计。字段字典至少包含字段名、数据源、字段含义、可得时间、是否贷前可得、是否人工结果、是否贷后表现、是否稳定供应、处理结论。若字段可得时间晚于审批/观察时间点，必须强制剔除。

```python
def check_time_leakage(available_time, decision_time):
    if available_time in (None, '') or decision_time in (None, ''):
        return False
    try:
        return pd.to_datetime(available_time) > pd.to_datetime(decision_time)
    except Exception:
        return False


def audit_fields(feature_cols, field_meta=None, decision_time=None):
    field_meta = field_meta or {}
    risky_keywords = [
        'overdue', 'dpd', 'due_date', 'm0', 'm1', 'm2', 'ever_30', 'ever30', 'collection', 'write_off',
        'repay', 'repayment', 'settle', 'default', 'delinquency', '逾期', '逾期天数', '逾期金额', '催收',
        '还款', '核销', '坏账', '违约', '放款后', '审批结果', '人工审核', '拒绝原因', '贷后', '结清'
    ]
    rows = []
    for col in feature_cols:
        meta = field_meta.get(col, {})
        text = (col + ' ' + str(meta.get('meaning', '')) + ' ' + str(meta.get('available_time', ''))).lower()
        keyword_hit = [kw for kw in risky_keywords if kw.lower() in text]
        pre_decision_available = bool(meta.get('pre_decision_available', True))
        field_decision_time = meta.get('decision_time', decision_time)
        time_leakage_flag = check_time_leakage(meta.get('available_time', ''), field_decision_time)
        leakage_flag = bool(keyword_hit) or (not pre_decision_available) or bool(meta.get('post_loan_field', False)) or time_leakage_flag
        rows.append({
            'feature': col,
            'source': meta.get('source', ''),
            'meaning': meta.get('meaning', ''),
            'available_time': meta.get('available_time', ''),
            'pre_decision_available': pre_decision_available,
            'post_loan_field': bool(meta.get('post_loan_field', False)),
            'keyword_hit': ','.join(keyword_hit),
            'time_leakage_flag': time_leakage_flag,
            'leakage_flag': leakage_flag,
            'decision': 'drop' if leakage_flag else 'keep',
        })
    return pd.DataFrame(rows)
```

## 阶段 1：数据质量

```python
def data_quality(df, feature_cols, special_values=None):
    special_values = special_values or {}
    total = len(df)
    rows = []
    for col in feature_cols:
        s = df[col]
        vc = s.value_counts(dropna=True)
        rows.append({
            'feature': col,
            'dtype': str(s.dtype),
            'sample_count': total,
            'missing_count': int(s.isna().sum()),
            'missing_rate': float(s.isna().mean()),
            'coverage_rate': float(s.notna().mean()),
            'unique_count': int(s.nunique(dropna=True)),
            'unique_rate': safe_rate(int(s.nunique(dropna=True)), total),
            'top1_value': str(vc.index[0]) if len(vc) else '',
            'top1_rate': safe_rate(int(vc.iloc[0]), total) if len(vc) else 0.0,
            'special_rate': float(s.isin(special_values.get(col, [])).mean()) if col in special_values else 0.0,
            'is_constant': int(s.nunique(dropna=True)) <= 1,
            'is_high_cardinality': int(s.nunique(dropna=True)) > max(50, int(total * 0.2)),
        })
    return pd.DataFrame(rows)


def outlier_summary(df, feature_cols):
    rows = []
    for col in feature_cols:
        if not pd.api.types.is_numeric_dtype(df[col]):
            continue
        s = df[col].dropna()
        if s.empty:
            continue
        q1, q3 = s.quantile(0.25), s.quantile(0.75)
        iqr = q3 - q1
        lower, upper = q1 - 1.5 * iqr, q3 + 1.5 * iqr
        rows.append({'feature': col, 'lower_bound': lower, 'upper_bound': upper, 'outlier_rate': float(((df[col] < lower) | (df[col] > upper)).mean())})
    return pd.DataFrame(rows)
```

## 阶段 2：分箱、WOE、IV

数值变量优先 `qcut` 等频分箱；类别变量保留 Top N，其余归 `OTHER`；缺失统一为 `MISSING`。数值分箱输出必须是有序 `pd.Categorical`（顺序：`MISSING` → 区间升序 → `SPECIAL`），单调性检查与合并复用该顺序。调用顺序固定为 `build_bin_rules` -> `apply_bin_rules` -> `enforce_monotonic_bins` -> `build_woe_iv`；单调性不满足时优先业务解释，无法解释则合并相邻分箱并输出 `bin_merge_log.csv`。分箱规则（含 `variable_type`、切点/类别映射）保存为 `bin_rules.json` 供 OOT 与未来样本复用；逐箱明细输出 `bin_detail.csv`，WOE 映射输出 `woe_rules.json`。

```python
def bin_numeric_series(s, bins=10, special_values=None):
    special_values = special_values or []
    result = pd.Series(index=s.index, dtype='object')
    special_mask = s.isin(special_values) if special_values else pd.Series(False, index=s.index)
    missing_mask = s.isna() & (~special_mask)
    result.loc[special_mask] = 'SPECIAL'
    result.loc[missing_mask] = 'MISSING'
    regular = s.loc[~special_mask & ~missing_mask]
    if regular.nunique(dropna=True) <= 1:
        result.loc[regular.index] = 'ALL'
        return result.fillna('MISSING')
    try:
        result.loc[regular.index] = pd.qcut(regular, q=bins, duplicates='drop').astype(str)
    except Exception:
        result.loc[regular.index] = pd.cut(regular, bins=min(bins, regular.nunique()), duplicates='drop').astype(str)
    return result.fillna('MISSING')


def bin_categorical_series(s, max_levels=20):
    result = s.astype('object').where(s.notna(), 'MISSING').astype(str)
    top_values = set(result.value_counts().head(max_levels).index.tolist())
    return result.where(result.isin(top_values), 'OTHER')


def build_binned_frame(df, feature_cols, bins=10, max_levels=20, special_values=None):
    bin_rules = build_bin_rules(df, feature_cols, bins=bins, max_levels=max_levels, special_values=special_values)
    binned = apply_bin_rules(df[feature_cols], bin_rules)
    return binned, bin_rules


def build_bin_rules(df, feature_cols, bins=10, max_levels=20, special_values=None):
    special_values = special_values or {}
    rules = {}
    for col in feature_cols:
        s = df[col]
        if pd.api.types.is_numeric_dtype(s):
            regular = s.loc[~s.isna() & ~s.isin(special_values.get(col, []))]
            if regular.nunique(dropna=True) <= 1:
                cut_points = []
            else:
                try:
                    cut_points = sorted(pd.qcut(regular, q=bins, duplicates='drop').cat.categories.right.astype(float).tolist())
                    cut_points = cut_points[:-1]
                except Exception:
                    cut_points = sorted(pd.cut(regular, bins=min(bins, regular.nunique()), duplicates='drop').cat.categories.right.astype(float).tolist())[:-1]
            rules[col] = {'type': 'numeric', 'variable_type': 'numeric_continuous', 'cut_points': cut_points, 'special_values': special_values.get(col, [])}
        else:
            top_values = s.astype('object').where(s.notna(), 'MISSING').astype(str).value_counts().head(max_levels).index.tolist()
            rules[col] = {'type': 'categorical', 'variable_type': 'categorical', 'levels': top_values}
    return rules


def ordered_numeric_categories(cuts, has_special=False):
    interval_labels = pd.IntervalIndex.from_breaks(cuts).astype(str).tolist()
    categories = ['MISSING'] + interval_labels
    if has_special:
        categories.append('SPECIAL')
    return categories


def ordered_labels_from_binned(binned_s):
    present = set(binned_s.astype(str).dropna().tolist())
    if isinstance(binned_s.dtype, pd.CategoricalDtype) and binned_s.cat.ordered:
        return [str(label) for label in binned_s.cat.categories if str(label) in present]
    return sorted(present)


def apply_bin_rules(df, bin_rules):
    missing_cols = set(bin_rules.keys()) - set(df.columns)
    if missing_cols:
        raise KeyError('bin_rules contains columns not in df: %s' % sorted(missing_cols))
    binned = pd.DataFrame(index=df.index)
    for col, rule in bin_rules.items():
        s = df[col]
        if rule['type'] == 'numeric':
            result = pd.Series(index=s.index, dtype='object')
            special = rule.get('special_values', [])
            special_mask = s.isin(special) if special else pd.Series(False, index=s.index)
            missing_mask = s.isna() & (~special_mask)
            result.loc[special_mask] = 'SPECIAL'
            result.loc[missing_mask] = 'MISSING'
            cuts = [-np.inf] + list(rule.get('cut_points', [])) + [np.inf]
            regular = s.loc[~special_mask & ~missing_mask]
            result.loc[regular.index] = pd.cut(regular, bins=cuts, duplicates='drop').astype(str)
            categories = ordered_numeric_categories(cuts, has_special=bool(special))
            binned[col] = pd.Categorical(result.fillna('MISSING'), categories=categories, ordered=True)
        else:
            levels = set(rule.get('levels', []))
            values = s.astype('object').where(s.notna(), 'MISSING').astype(str)
            binned[col] = values.where(values.isin(levels), 'OTHER')
    return binned


def woe_iv_for_binned_feature(binned_s, target_s, feature):
    total = len(target_s)
    total_bad = int(target_s.sum())
    total_good = total - total_bad
    overall_bad_rate = safe_rate(total_bad, total)
    rows = []
    variable_type = 'numeric_continuous' if isinstance(binned_s.dtype, pd.CategoricalDtype) and binned_s.cat.ordered else 'categorical'
    temp = pd.DataFrame({'bin_label': binned_s.astype(str), 'target': target_s.astype(int)})
    for bin_order, bin_label in enumerate(ordered_labels_from_binned(binned_s)):
        group = temp[temp['bin_label'] == str(bin_label)]
        bad = int(group['target'].sum())
        sample_count = len(group)
        good = sample_count - bad
        bad_dist = safe_rate(bad, total_bad)
        good_dist = safe_rate(good, total_good)
        woe = np.log((good_dist + EPSILON) / (bad_dist + EPSILON))
        iv_component = (good_dist - bad_dist) * woe
        bad_rate = safe_rate(bad, sample_count)
        rows.append({
            'feature': feature,
            'variable_type': variable_type,
            'bin_order': bin_order,
            'bin_label': str(bin_label),
            'sample_count': sample_count,
            'sample_rate': safe_rate(sample_count, total),
            'good_count': good,
            'bad_count': bad,
            'bad_rate': bad_rate,
            'overall_bad_rate': overall_bad_rate,
            'lift': safe_rate(bad_rate, overall_bad_rate),
            'woe': woe,
            'iv_component': iv_component,
        })
    return pd.DataFrame(rows)


def build_woe_iv(df, target, binned, feature_cols):
    if not isinstance(target, str) or target not in df.columns:
        raise TypeError('target must be a column name string present in df')
    detail_frames = []
    summary_rows = []
    for col in feature_cols:
        detail = woe_iv_for_binned_feature(binned[col], df[target], col)
        iv = float(detail['iv_component'].sum()) if len(detail) else 0.0
        detail_frames.append(detail)
        summary_rows.append({'feature': col, 'iv': iv, 'bin_count': int(detail['bin_label'].nunique())})
    return pd.concat(detail_frames, ignore_index=True), pd.DataFrame(summary_rows).sort_values('iv', ascending=False)


def apply_woe_transform(binned, bin_detail):
    woe_df = pd.DataFrame(index=binned.index)
    for feature, group in bin_detail.groupby('feature'):
        mapping = dict(zip(group['bin_label'].astype(str), group['woe']))
        woe_df[feature] = binned[feature].astype(str).map(mapping).fillna(0.0)
    return woe_df


def woe_rules_to_json(bin_detail):
    """Serialize bin_detail WOE mapping to woe_rules.json structure: {feature: {bin_label: woe}}."""
    result = {}
    for feature, group in bin_detail.groupby('feature'):
        result[str(feature)] = {str(bl): float(w) for bl, w in zip(group['bin_label'], group['woe'])}
    return result


def monotonicity_check(bin_detail):
    rows = []
    for feature, group in bin_detail.groupby('feature', sort=False):
        ordered = group.copy()
        if 'bin_order' in ordered.columns:
            ordered = ordered.sort_values('bin_order')
        ordered = ordered.reset_index(drop=True)
        variable_type = ordered.get('variable_type', pd.Series(['categorical'])).iloc[0]
        if variable_type != 'numeric_continuous':
            rows.append({
                'feature': feature,
                'bin_count': len(ordered),
                'non_decreasing': None,
                'non_increasing': None,
                'monotonic_flag': None,
                'bad_rate_path': '',
                'reason': 'categorical feature has no natural order; skipped',
            })
            continue
        regular = ordered[~ordered['bin_label'].isin(['MISSING', 'SPECIAL'])].reset_index(drop=True)
        rates = regular['bad_rate'].astype(float).tolist()
        non_decreasing = all(rates[i] <= rates[i + 1] + EPSILON for i in range(len(rates) - 1))
        non_increasing = all(rates[i] + EPSILON >= rates[i + 1] for i in range(len(rates) - 1))
        rows.append({
            'feature': feature,
            'bin_count': len(ordered),
            'non_decreasing': non_decreasing,
            'non_increasing': non_increasing,
            'monotonic_flag': non_decreasing or non_increasing,
            'bad_rate_path': ' -> '.join(['%.4f' % x for x in rates]),
            'reason': '',
        })
    return pd.DataFrame(rows)


def merge_log_for_non_monotonic(bin_detail):
    check = monotonicity_check(bin_detail)
    rows = []
    for _, row in check[check['monotonic_flag'] == False].iterrows():
        rows.append({'feature': row['feature'], 'issue': 'non_monotonic_bad_rate', 'bad_rate_path': row['bad_rate_path'], 'suggestion': 'merge adjacent bins or keep with business exception'})
    return pd.DataFrame(rows)


def enforce_monotonic_bins(df, binned, target, bin_rules, direction='auto', min_bins=3):
    fixed = binned.copy()
    updated_rules = dict((k, dict(v)) for k, v in bin_rules.items())
    logs = []
    for feature in fixed.columns:
        if updated_rules.get(feature, {}).get('type') != 'numeric':
            continue
        while True:
            detail = woe_iv_for_binned_feature(fixed[feature], target, feature).reset_index(drop=True)
            regular = detail[~detail['bin_label'].isin(['MISSING', 'SPECIAL'])].reset_index(drop=True)
            if len(regular) <= min_bins:
                break
            cut_points = list(updated_rules.get(feature, {}).get('cut_points', []))
            if len(cut_points) != len(regular) - 1:
                logs.append({'feature': feature, 'merged_from': '', 'removed_cut_point': '', 'reason': 'skip_cut_point_mismatch', 'direction': direction})
                break
            rates = regular['bad_rate'].astype(float).tolist()
            if direction == 'auto':
                trend = 'increasing' if rates[-1] >= rates[0] else 'decreasing'
            else:
                trend = direction
            violations = []
            for i in range(len(rates) - 1):
                bad_order = (trend == 'increasing' and rates[i] > rates[i + 1] + EPSILON) or (trend == 'decreasing' and rates[i] + EPSILON < rates[i + 1])
                if bad_order:
                    violations.append((i, abs(rates[i] - rates[i + 1])))
            if not violations:
                break
            merge_idx = sorted(violations, key=lambda x: x[1], reverse=True)[0][0]
            left_label = regular.loc[merge_idx, 'bin_label']
            right_label = regular.loc[merge_idx + 1, 'bin_label']
            removed_cut_point = cut_points.pop(merge_idx)
            updated_rules[feature]['cut_points'] = cut_points
            fixed[feature] = apply_bin_rules(df[[feature]], {feature: updated_rules[feature]})[feature]
            logs.append({'feature': feature, 'merged_from': '%s,%s' % (left_label, right_label), 'removed_cut_point': removed_cut_point, 'reason': 'monotonicity_violation', 'direction': trend})
    return fixed, updated_rules, pd.DataFrame(logs)
```

## 阶段 3：PSI 与稳定性

```python
def psi_from_distribution(expected_dist, actual_dist):
    all_bins = set(expected_dist.index).union(set(actual_dist.index))
    value = 0.0
    for b in all_bins:
        e = float(expected_dist.get(b, 0.0)) + EPSILON
        a = float(actual_dist.get(b, 0.0)) + EPSILON
        value += (a - e) * np.log(a / e)
    return float(value)


def psi_by_bins(train_binned, oot_binned, feature_cols, test_binned=None):
    summary_rows = []
    detail_rows = []
    for col in feature_cols:
        train_dist = train_binned[col].astype(str).value_counts(normalize=True, dropna=False)
        oot_dist = oot_binned[col].astype(str).value_counts(normalize=True, dropna=False)
        train_oot_psi = psi_from_distribution(train_dist, oot_dist)
        psi_level = 'stable' if train_oot_psi < PSI_STABLE_THRESHOLD else ('watch' if train_oot_psi <= PSI_WATCH_THRESHOLD else 'unstable')
        row = {'feature': col, 'train_oot_psi': train_oot_psi, 'psi': train_oot_psi, 'psi_level': psi_level}
        test_dist = None
        if test_binned is not None:
            test_dist = test_binned[col].astype(str).value_counts(normalize=True, dropna=False)
            row['train_test_psi'] = psi_from_distribution(train_dist, test_dist)
            row['test_oot_psi'] = psi_from_distribution(test_dist, oot_dist)
        summary_rows.append(row)
        all_bins = set(train_dist.index).union(set(oot_dist.index))
        if test_dist is not None:
            all_bins = all_bins.union(set(test_dist.index))
        for bin_label in sorted(all_bins):
            train_pct = float(train_dist.get(bin_label, 0.0))
            test_pct = float(test_dist.get(bin_label, 0.0)) if test_dist is not None else None
            oot_pct = float(oot_dist.get(bin_label, 0.0))
            detail_rows.append({'feature': col, 'bin_label': bin_label, 'train_pct': train_pct, 'test_pct': test_pct, 'oot_pct': oot_pct, 'train_oot_delta': oot_pct - train_pct, 'train_test_delta': None if test_pct is None else test_pct - train_pct, 'test_oot_delta': None if test_pct is None else oot_pct - test_pct})
    return pd.DataFrame(summary_rows), pd.DataFrame(detail_rows)
```

PSI 必须优先基于训练集分箱规则后的分箱分布计算，而不是对 train/OOT 各自重新分箱。输出 `psi_table.csv` 记录 `train_oot_psi`；如传入 test 集，还要记录 `train_test_psi` 和 `test_oot_psi`。输出 `bin_psi_detail.csv` 定位具体漂移分箱。

## 阶段 4：KS/AUC

```python
def ks_score(score, target):
    temp = pd.DataFrame({'score': score, 'target': target}).dropna()
    total_bad = float(temp['target'].sum())
    total_good = float(len(temp) - total_bad)
    if total_bad == 0 or total_good == 0:
        return np.nan
    fpr, tpr, _ = roc_curve(temp['target'], temp['score'])
    return float(np.max(tpr - fpr))


def feature_quality_from_woe(woe_df, target_s, iv_summary):
    """Compute IV / KS / AUC per feature.

    WOE convention here is "higher WOE -> lower risk", so roc_auc_score(y, woe)
    measures the probability that a good sample ranks above a bad sample. We
    fold the score with max(auc, 1-auc) so the reported AUC is always >= 0.5
    and reflects discriminative power regardless of sign convention.
    """
    rows = []
    iv_map = dict(zip(iv_summary['feature'], iv_summary['iv']))
    for col in woe_df.columns:
        score = woe_df[col].fillna(0.0)
        try:
            raw_auc = float(roc_auc_score(target_s, score))
            auc = max(raw_auc, 1.0 - raw_auc)
        except Exception:
            auc = np.nan
        rows.append({'feature': col, 'iv': iv_map.get(col, 0.0), 'ks': ks_score(score, target_s), 'auc': auc})
    return pd.DataFrame(rows).sort_values('iv', ascending=False)


def feature_correlation(woe_df, iv_summary, threshold=0.7):
    corr = woe_df.corr(method='spearman').abs()
    iv_map = dict(zip(iv_summary['feature'], iv_summary['iv']))
    rows = []
    cols = list(corr.columns)
    for i, left in enumerate(cols):
        for right in cols[i + 1:]:
            value = float(corr.loc[left, right])
            if value >= threshold:
                drop_feature = left if iv_map.get(left, 0.0) < iv_map.get(right, 0.0) else right
                rows.append({'feature_left': left, 'feature_right': right, 'spearman_corr': value, 'suggest_drop': drop_feature, 'reason': 'high_correlation'})
    return pd.DataFrame(rows)


def build_feature_drop_reason(quality_df=None, leakage_df=None, corr_df=None, psi_df=None, manual_drops=None):
    """Aggregate drop reasons from all stages into feature_drop_reason.csv.

    quality_df : output of data_quality()
    leakage_df : output of audit_fields()
    corr_df    : output of feature_correlation()
    psi_df     : summary output of psi_by_bins()
    manual_drops: list of {'feature': ..., 'reason': ...}
    """
    rows = []
    if quality_df is not None:
        for _, r in quality_df.iterrows():
            if r.get('is_constant'):
                rows.append({'feature': r['feature'], 'drop_stage': 'data_quality', 'drop_reason': 'constant_feature'})
            elif float(r.get('missing_rate', 0)) >= 0.9:
                rows.append({'feature': r['feature'], 'drop_stage': 'data_quality', 'drop_reason': 'missing_rate_ge_90pct'})
    if leakage_df is not None:
        for _, r in leakage_df[leakage_df.get('decision', pd.Series(dtype=str)) == 'drop'].iterrows():
            kw = str(r.get('keyword_hit', ''))
            reason = kw if kw else ('time_leakage' if r.get('time_leakage_flag') else 'post_loan_field')
            rows.append({'feature': r['feature'], 'drop_stage': 'leakage_audit', 'drop_reason': reason})
    if corr_df is not None:
        for _, r in corr_df.iterrows():
            keep = r['feature_left'] if r['suggest_drop'] == r['feature_right'] else r['feature_right']
            rows.append({'feature': r['suggest_drop'], 'drop_stage': 'correlation', 'drop_reason': 'high_corr_with_%s_spearman=%.3f' % (keep, r['spearman_corr'])})
    if psi_df is not None and 'psi_level' in psi_df.columns:
        for _, r in psi_df[psi_df['psi_level'] == 'unstable'].iterrows():
            rows.append({'feature': r['feature'], 'drop_stage': 'psi_stability', 'drop_reason': 'psi_unstable_%.4f' % float(r.get('train_oot_psi', 0))})
    for item in (manual_drops or []):
        rows.append({'feature': item['feature'], 'drop_stage': 'manual', 'drop_reason': item.get('reason') or 'manual_exclude_reason_required'})
    return pd.DataFrame(rows)
```

## 阶段 5：决策树规则挖掘与 Graphviz 图片

决策树输入必须使用分箱后的整数编码（而非 WOE 值），保证树规则能还原为业务区间：数值分箱沿用有序分箱顺序；无序分类变量的 `<=` 切分只代表编码集合，必须通过 `decode_condition` 还原为类别集合并提示该限制。每个叶子输出一条候选规则，必须含正负样本数、触碰率、坏比例、lift 和 `rule_readable` 业务可读规则。`render_tree_graphviz` 节点按 `bad_rate/overall_bad_rate` 上色（绿 → 红，叶子加粗），label 中 `\n` 以单反斜杠写入 `.dot`。

```python
def label_encode_bins(binned, categorical_cols=None):
    """Encode binned frame to integers for decision-tree input using OrdinalEncoder.

    For ordered numeric Categoricals the encoding preserves bin order by
    supplying the full cat.categories list explicitly.  Unordered (categorical)
    columns use the sorted unique-value list so that train/test/OOT are always
    encoded identically.  Unknown labels are encoded as -1.

    Returns
    -------
    encoded : DataFrame of int codes
    mappings : dict {col: {'variable_type', 'label_to_code', 'code_to_label',
                           '_encoder', '_col_index'}}
               '_encoder' is the fitted OrdinalEncoder stored only on the
               first column's mapping (single object, no duplication);
               '_col_index' is the position of the column within that encoder.
               apply_label_encode uses the 'label_to_code' dicts derived from
               the same encoder categories for column-by-column lookup.
    """
    categorical_cols = set(categorical_cols or [])
    col_list = list(binned.columns)
    col_categories = []
    mappings = {}

    for col in col_list:
        if isinstance(binned[col].dtype, pd.CategoricalDtype) and binned[col].cat.ordered:
            labels = [str(label) for label in binned[col].cat.categories]
            variable_type = 'numeric_continuous'
        else:
            labels = sorted(binned[col].astype(str).unique().tolist())
            variable_type = 'categorical' if col in categorical_cols else 'numeric_continuous'
        col_categories.append(labels)
        mappings[col] = {
            'variable_type': variable_type,
            'label_to_code': {label: idx for idx, label in enumerate(labels)},
            'code_to_label': {idx: label for idx, label in enumerate(labels)},
        }

    enc = OrdinalEncoder(
        categories=col_categories,
        handle_unknown='use_encoded_value',
        unknown_value=-1,
        dtype=int,
    )
    str_frame = binned[col_list].astype(str)
    encoded_arr = enc.fit_transform(str_frame)
    encoded = pd.DataFrame(encoded_arr, index=binned.index, columns=col_list)

    # Store the encoder once (on the first column) and record each column's position
    # within the encoder for inspection / serialisation purposes.
    for i, col in enumerate(col_list):
        if i == 0:
            mappings[col]['_encoder'] = enc
        mappings[col]['_col_index'] = i

    return encoded, mappings


def apply_label_encode(binned, mappings):
    """Apply pre-built OrdinalEncoder mappings to a new binned frame (test/OOT).

    Reuses the `label_to_code` dicts derived from the training OrdinalEncoder so
    that integer codes are identical to training.  Unknown labels are encoded as
    -1, consistent with the training encoder.
    """
    encoded = pd.DataFrame(index=binned.index)
    for col, meta in mappings.items():
        if col not in binned.columns:
            continue
        mapping = meta.get('label_to_code', {})
        encoded[col] = binned[col].astype(str).map(mapping).fillna(-1).astype(int)
    return encoded


def fit_rule_tree(train_x, train_y, max_depth=3, min_samples_leaf=0.03, min_samples_split=0.06):
    n = len(train_y)
    leaf_floor = max(30, int(min_samples_leaf * n)) if isinstance(min_samples_leaf, float) else max(30, int(min_samples_leaf))
    split_floor = max(50, int(min_samples_split * n)) if isinstance(min_samples_split, float) else max(50, int(min_samples_split))
    tree = DecisionTreeClassifier(
        criterion='entropy',
        max_depth=max_depth,
        min_samples_leaf=leaf_floor,
        min_samples_split=split_floor,
        random_state=20260427,
    )
    tree.fit(train_x, train_y.astype(int))
    return tree


def tree_node_metrics(tree, node_id, total_count, overall_bad_rate):
    """Compute per-node metrics from a fitted DecisionTreeClassifier.

    sklearn>=1.3 stores tree_.value as normalized class probabilities
    (rows sum to 1); older versions store raw (possibly weighted) class
    counts. We auto-detect via row sum and recover counts using
    weighted_n_node_samples so that good_count + bad_count == sample_count
    (rounded) in both regimes.
    """
    sample = int(tree.tree_.n_node_samples[node_id])
    weighted_n = float(tree.tree_.weighted_n_node_samples[node_id])
    raw = tree.tree_.value[node_id][0]
    raw_sum = float(np.sum(raw))
    if abs(raw_sum - 1.0) < 1e-6:
        # Probability mode: multiply by weighted samples to recover counts.
        good = int(round(float(raw[0]) * weighted_n))
        bad = int(round(float(raw[1]) * weighted_n)) if len(raw) > 1 else 0
    else:
        # Count mode (older sklearn or sample_weight provided as counts).
        good = int(round(float(raw[0])))
        bad = int(round(float(raw[1]))) if len(raw) > 1 else 0
    bad_rate = safe_rate(bad, good + bad)
    hit_rate = safe_rate(sample, total_count)
    return {'sample_count': sample, 'good_count': good, 'bad_count': bad, 'hit_rate': hit_rate, 'bad_rate': bad_rate, 'lift': safe_rate(bad_rate, overall_bad_rate)}


def decode_condition(feature, operator, threshold, bin_mappings):
    meta = bin_mappings.get(feature, {})
    mapping = meta.get('code_to_label', {})
    if not mapping:
        return '%s %s %.6f' % (feature, operator, threshold)
    if operator == '<=':
        labels = [label for code, label in mapping.items() if code <= int(np.floor(threshold))]
    else:
        labels = [label for code, label in mapping.items() if code > int(np.floor(threshold))]
    note = ' (categorical label-code split; no ordinal meaning)' if meta.get('variable_type') == 'categorical' else ''
    return '%s in [%s]%s' % (feature, ', '.join([str(x) for x in labels]), note)


def extract_tree_single_rules(tree, feature_names, train_y, bin_mappings=None):
    bin_mappings = bin_mappings or {}
    total_count = len(train_y)
    overall_bad_rate = float(pd.Series(train_y).mean())
    rows = []

    def walk(node_id, path):
        left_id = tree.tree_.children_left[node_id]
        right_id = tree.tree_.children_right[node_id]
        if left_id == _tree.TREE_LEAF and right_id == _tree.TREE_LEAF:
            metrics = tree_node_metrics(tree, node_id, total_count, overall_bad_rate)
            variables = sorted(set([p['feature'] for p in path]))
            rule_expression = ' AND '.join([p['expr'] for p in path]) if path else 'ALL'
            rule_readable = ' AND '.join([p['readable'] for p in path]) if path else 'ALL'
            rows.append({
                'rule_id': 'DT_R%05d' % (len(rows) + 1),
                'node_id': int(node_id),
                'rule_expression': rule_expression,
                'rule_readable': rule_readable,
                'rule_variables': ','.join(variables),
                'variable_count': len(variables),
                'sample_count': metrics['sample_count'],
                'good_count': metrics['good_count'],
                'bad_count': metrics['bad_count'],
                'hit_rate': metrics['hit_rate'],
                'bad_rate': metrics['bad_rate'],
                'lift': metrics['lift'],
                'overall_bad_rate': overall_bad_rate,
            })
            return
        feature = feature_names[tree.tree_.feature[node_id]]
        threshold = tree.tree_.threshold[node_id]
        walk(left_id, path + [{'feature': feature, 'expr': '%s <= %.6f' % (feature, threshold), 'readable': decode_condition(feature, '<=', threshold, bin_mappings)}])
        walk(right_id, path + [{'feature': feature, 'expr': '%s > %.6f' % (feature, threshold), 'readable': decode_condition(feature, '>', threshold, bin_mappings)}])

    walk(0, [])
    rules = pd.DataFrame(rows)
    if len(rules):
        rules = rules.sort_values(['lift', 'bad_rate', 'hit_rate'], ascending=[False, False, False]).reset_index(drop=True)
    return rules


def score_tree_rules_with_action(rules, min_hit_rate=0.01, min_bad_count=10, high_lift=2.0, medium_lift=1.5):
    scored = rules.copy()
    actions = []
    confidences = []
    for _, row in scored.iterrows():
        if row['hit_rate'] >= 0.03 and row['bad_count'] >= 30 and row['lift'] >= high_lift:
            actions.append('reject')
            confidences.append('HIGH')
        elif row['hit_rate'] >= min_hit_rate and row['bad_count'] >= min_bad_count and row['lift'] >= medium_lift:
            actions.append('review')
            confidences.append('MEDIUM')
        else:
            actions.append('pass_observe')
            confidences.append('LOW')
    scored['action'] = actions
    scored['confidence'] = confidences
    return scored


def rule_overlap_matrix(rule_masks):
    rule_ids = list(rule_masks.keys())
    rows = []
    for left in rule_ids:
        row = {'rule_id': left}
        left_mask = rule_masks[left]
        left_count = int(left_mask.sum())
        for right in rule_ids:
            right_mask = rule_masks[right]
            overlap = int((left_mask & right_mask).sum())
            row[right] = safe_rate(overlap, left_count)
        rows.append(row)
    return pd.DataFrame(rows)


def render_tree_graphviz(tree, feature_names, train_y, output_prefix):
    """Render tree to .dot/.png with newline-correct labels and bad_rate coloring.

    Label uses DOT's '\\n' line-break (single backslash + n in the file), so we
    must NOT escape backslashes; only '"' is escaped. Each node is filled by
    bad_rate / overall_bad_rate: green (safe) -> red (risky); leaf nodes are
    drawn with a bold border for emphasis.
    """
    total_count = len(train_y)
    overall_bad_rate = float(pd.Series(train_y).mean())
    try:
        import graphviz
    except Exception as exc:
        graphviz = None
        print('graphviz import failed:', exc)
    lines = [
        'digraph Tree {',
        'node [shape=box, style="filled,rounded", fontname="Microsoft YaHei"];',
        'edge [fontname="Microsoft YaHei"];',
    ]

    def dot_escape_label(value):
        # Only escape '"'; keep '\\n' as DOT line break.
        return str(value).replace('"', '\\"')

    def node_fillcolor(bad_rate):
        # Map bad_rate/overall to hue: 0 (green) when lift<=0, 1 (red) when lift>=2.
        ratio = 0.5 if overall_bad_rate <= 0 else min(bad_rate / (overall_bad_rate * 2.0), 1.0)
        ratio = max(0.0, ratio)
        hue = (1.0 - ratio) * 0.33  # 0.33 green -> 0.0 red
        return '%.3f %.3f %.3f' % (hue, 0.35, 1.0)

    def label(node_id, m):
        # Use raw-style backslash-n so the .dot file contains literal '\\n'.
        return (r'node=%d\nsample=%d\ngood=%d bad=%d\n'
                r'hit=%.2f%% bad_rate=%.2f%% lift=%.3f') % (
            node_id, m['sample_count'], m['good_count'], m['bad_count'],
            m['hit_rate'] * 100, m['bad_rate'] * 100, m['lift'])

    def walk(node_id):
        m = tree_node_metrics(tree, node_id, total_count, overall_bad_rate)
        left_id = tree.tree_.children_left[node_id]
        right_id = tree.tree_.children_right[node_id]
        is_leaf = left_id == _tree.TREE_LEAF and right_id == _tree.TREE_LEAF
        attrs = 'label="%s", fillcolor="%s"' % (dot_escape_label(label(node_id, m)), node_fillcolor(m['bad_rate']))
        if is_leaf:
            attrs += ', penwidth=2'
        lines.append('%d [%s];' % (node_id, attrs))
        if is_leaf:
            return
        feature = feature_names[tree.tree_.feature[node_id]]
        threshold = tree.tree_.threshold[node_id]
        lines.append('%d -> %d [label="%s <= %.6f"];' % (node_id, left_id, dot_escape_label(feature), threshold))
        lines.append('%d -> %d [label="%s > %.6f"];' % (node_id, right_id, dot_escape_label(feature), threshold))
        walk(left_id)
        walk(right_id)

    walk(0)
    lines.append('}')
    dot_path = output_prefix + '.dot'
    with open(dot_path, 'w', encoding='utf-8') as f:
        f.write('\n'.join(lines))
    png_path = ''
    if graphviz is not None:
        try:
            src = graphviz.Source('\n'.join(lines), format='png')
            png_path = src.render(output_prefix, cleanup=True)
        except Exception as exc:
            print('graphviz png render failed:', exc)
    return dot_path, png_path
```

## 阶段 5.1：单变量规则挖掘与评估

从 `bin_detail` 每个分箱直接提取单变量候选规则，不依赖决策树。每条规则代表"变量落入某分箱"。必须通过 `build_bin_masks` 基于 binned frame 构建掩码（而非 `df.eval`），在 train/test/OOT 上分别评估，输出 `single_rule_candidates.csv`（含训练集指标）和 `single_var_rule_eval.csv`（含跨集指标）。

```python
def extract_single_var_rules(df_train, binned_train, target, feature_cols, bin_detail):
    """从 bin_detail 提取单变量候选规则，输出字段与决策树规则表对齐。"""
    total = len(df_train)
    total_bad = int(df_train[target].sum())
    overall_bad_rate = safe_rate(total_bad, total)
    rows = []
    counter = [0]
    for feature in feature_cols:
        feat_detail = bin_detail[bin_detail['feature'] == feature]
        for _, bin_row in feat_detail.iterrows():
            counter[0] += 1
            bin_label = str(bin_row['bin_label'])
            rows.append({
                'rule_id': 'SV_R%05d' % counter[0],
                'source': 'single_var',
                'feature': feature,
                'bin_label': bin_label,
                'rule_readable': '%s in [%s]' % (feature, bin_label),
                'rule_variables': feature,
                'variable_count': 1,
                'sample_count': int(bin_row.get('sample_count', 0)),
                'good_count': int(bin_row.get('good_count', 0)),
                'bad_count': int(bin_row.get('bad_count', 0)),
                'hit_rate': float(bin_row.get('sample_rate', 0.0)),
                'bad_rate': float(bin_row.get('bad_rate', 0.0)),
                'lift': float(bin_row.get('lift', 0.0)),
                'overall_bad_rate': overall_bad_rate,
                'woe': float(bin_row.get('woe', 0.0)),
                'iv_component': float(bin_row.get('iv_component', 0.0)),
            })
    return pd.DataFrame(rows)


def build_bin_masks(binned, single_var_rules):
    """Build rule masks from a binned frame (avoids df.eval column-name issues).

    Each mask is True where the feature's bin label equals the rule's bin_label.
    """
    masks = {}
    for _, row in single_var_rules.iterrows():
        feature = row['feature']
        bin_label = str(row['bin_label'])
        if feature in binned.columns:
            masks[row['rule_id']] = binned[feature].astype(str) == bin_label
        else:
            masks[row['rule_id']] = pd.Series(False, index=binned.index)
    return masks


def filter_rule_candidates(rules, min_hit_rate=0.01, min_bad_count=10, min_lift=1.5, max_bad_rate=None):
    """Filter candidate rules by minimum quality thresholds."""
    mask = (
        (rules['hit_rate'] >= min_hit_rate) &
        (rules['bad_count'] >= min_bad_count) &
        (rules['lift'] >= min_lift)
    )
    if max_bad_rate is not None:
        mask = mask & (rules['bad_rate'] <= max_bad_rate)
    return rules[mask].reset_index(drop=True)


def evaluate_single_var_rules_cross_set(df, binned, single_var_rules, target, sample_type_col='sample_type'):
    """Evaluate each single-variable rule on train/test/oot separately.

    Returns single_var_rule_eval.csv with columns:
      rule_id, segment, hit_rate, bad_rate, lift, pass_bad_rate,
      hit_count, bad_count, sample_count.
    """
    masks = build_bin_masks(binned, single_var_rules)
    rows = []
    for seg in ['train', 'test', 'oot']:
        if sample_type_col in df.columns:
            sub_df = df[df[sample_type_col] == seg]
            sub_binned = binned.loc[sub_df.index]
        else:
            sub_df = df
            sub_binned = binned
        sub_masks = {rid: masks[rid].loc[sub_df.index] for rid in masks if rid in masks}
        for rule_id, mask in sub_masks.items():
            sim = simulate_rule(sub_df, mask, target, rule_id=rule_id, segment=seg)
            rows.append(sim)
    return pd.DataFrame(rows)
```

## 阶段 5.2：多规则组合挖掘

在单变量规则和决策树规则筛选出候选集后，枚举 `top_n` 条规则的两两（或三三）OR 组合，评估联合命中率、坏账率和 lift，输出 `rule_combination_candidates.csv`。组合规则动作仍以 `simulate_combined_rules` 评估，不另行修改分箱。

```python
def mine_rule_combinations(df, candidate_rule_ids, rule_masks, target,
                           max_combo_size=2, top_n=20,
                           min_hit_rate=0.01, min_bad_count=10, min_lift=1.2):
    """Enumerate OR combinations of top_n candidate rules up to max_combo_size.

    Returns rule_combination_candidates.csv sorted by lift descending.
    """
    from itertools import combinations as _combinations
    candidates = candidate_rule_ids[:top_n]
    rows = []
    counter = [0]
    for combo_size in range(2, max_combo_size + 1):
        for combo in _combinations(candidates, combo_size):
            counter[0] += 1
            combined = pd.Series(False, index=df.index)
            for rid in combo:
                if rid in rule_masks:
                    combined = combined | rule_masks[rid]
            sim = simulate_rule(df, combined, target,
                                rule_id='COMBO_%05d' % counter[0], segment='ALL')
            sim['combo_rule_ids'] = ','.join(combo)
            sim['combo_size'] = combo_size
            rows.append(sim)
    result = pd.DataFrame(rows)
    if len(result):
        result = result[
            (result['hit_rate'] >= min_hit_rate) &
            (result['hit_bad_count'] >= min_bad_count) &
            (result['lift'] >= min_lift)
        ].sort_values(['lift', 'hit_bad_rate'], ascending=[False, False]).reset_index(drop=True)
    return result
```

## 阶段 6：规则模拟

规则模拟必须同时覆盖**可观测样本**与**全量样本（含历史被拒）**两套口径：

- `simulate_rule` / `simulate_combined_rules`：基于可观测样本，输出真实命中坏率、lift、捕获坏样本率，用于评估规则区分力。
- `simulate_rule_full_population`：基于全量样本（observable + rejected），用 reject inference 估算被拒客户的坏率。优先按用户提供的 `segment_lift_map`（如不同来源/客群的历史 lift）映射；未提示可用字段或分层时，统一对历史被拒客户使用默认 `rejected_lift=1.5`，用于评估规则对真实通过率与全量坏率的影响。

两套模拟结果分别落到 `rule_simulation.csv` 与 `rule_simulation_full.csv`，禁止只输出其一。模拟至少覆盖 train/test/oot 总体、按月、按关键客群/产品/渠道分层（渠道、产品、地区、客群类型、新老客、额度区间等）；如数据缺少分层字段，必须在 `strategy_summary.md` 说明无法分层验证的限制。

```python
def build_rule_masks(df, rules):
    """Build boolean masks for decision-tree rules using df.eval.

    IMPORTANT: rule_expression column names must be valid Python identifiers
    (no spaces, no special characters) — guaranteed when using label_encode_bins
    output as the df.  Single-variable rules should use build_bin_masks instead.
    """
    masks = {}
    for _, row in rules.iterrows():
        expr = row['rule_expression']
        if expr == 'ALL':
            masks[row['rule_id']] = pd.Series(True, index=df.index)
        else:
            try:
                masks[row['rule_id']] = df.eval(expr.replace(' AND ', ' and '))
            except Exception:
                masks[row['rule_id']] = pd.Series(False, index=df.index)
    return masks


def simulate_rule(df, mask, target, rule_id='', segment='ALL'):
    total = len(df)
    total_bad = int(df[target].sum())
    hit = df.loc[mask]
    hit_count = len(hit)
    hit_bad = int(hit[target].sum()) if hit_count else 0
    pass_df = df.loc[~mask]
    pass_count = len(pass_df)
    pass_bad = int(pass_df[target].sum()) if pass_count else 0
    overall_bad_rate = safe_rate(total_bad, total)
    hit_bad_rate = safe_rate(hit_bad, hit_count)
    return {
        'segment': segment,
        'rule_id': rule_id,
        'sample_count': total,
        'bad_count': total_bad,
        'overall_bad_rate': overall_bad_rate,
        'hit_count': hit_count,
        'hit_rate': safe_rate(hit_count, total),
        'hit_bad_count': hit_bad,
        'hit_bad_rate': hit_bad_rate,
        'lift': safe_rate(hit_bad_rate, overall_bad_rate),
        'pass_count': pass_count,
        'pass_rate': safe_rate(pass_count, total),
        'pass_bad_count': pass_bad,
        'pass_bad_rate': safe_rate(pass_bad, pass_count),
        'captured_bad_rate': safe_rate(hit_bad, total_bad),
        'false_reject_good_count': hit_count - hit_bad,
    }


def simulate_rule_full_population(df_full, mask_full, target,
                                   rejected_lift=1.5, segment_lift_map=None,
                                   segment_col=None, rule_id='', segment='ALL'):
    """Simulate a rule on the FULL population (observable + rejected/no bad_flag).

    Observable rows (target not null) contribute actual bad counts.
    Rejected rows (target null) contribute an inferred bad count:
      expected_bad_per_row = observable_overall_bad_rate * row_lift
    where row_lift comes from segment_lift_map[df[segment_col]] when both are
    provided, otherwise falls back to `rejected_lift` (default 1.5 per spec).

    Returns the same shape as simulate_rule plus observable_*, rejected_*,
    full_*, and reject_inference_method fields.
    """
    obs_mask_all = df_full[target].notna()
    rej_mask_all = ~obs_mask_all
    overall_bad_rate = float(df_full.loc[obs_mask_all, target].mean()) if obs_mask_all.any() else 0.0

    # Observable side: real counts.
    obs_hit = mask_full & obs_mask_all
    obs_pass = (~mask_full) & obs_mask_all
    obs_hit_count = int(obs_hit.sum())
    obs_pass_count = int(obs_pass.sum())
    obs_hit_bad = int(df_full.loc[obs_hit, target].sum()) if obs_hit_count else 0
    obs_pass_bad = int(df_full.loc[obs_pass, target].sum()) if obs_pass_count else 0

    # Rejected side: inferred via lift.
    rej_hit = mask_full & rej_mask_all
    rej_pass = (~mask_full) & rej_mask_all
    rej_hit_count = int(rej_hit.sum())
    rej_pass_count = int(rej_pass.sum())
    if segment_col and segment_lift_map and segment_col in df_full.columns:
        lift_map = {str(k): float(v) for k, v in segment_lift_map.items()}
        row_lift = df_full[segment_col].astype(str).map(lift_map).fillna(rejected_lift)
        per_row_bad = overall_bad_rate * row_lift
        rej_hit_bad_est = float(per_row_bad.loc[rej_hit].sum())
        rej_pass_bad_est = float(per_row_bad.loc[rej_pass].sum())
        method = 'segment_lift(default=%.2f)' % rejected_lift
    else:
        rej_hit_bad_est = rej_hit_count * overall_bad_rate * rejected_lift
        rej_pass_bad_est = rej_pass_count * overall_bad_rate * rejected_lift
        method = 'default_lift_%.2f' % rejected_lift

    full_count = len(df_full)
    full_hit_count = obs_hit_count + rej_hit_count
    full_pass_count = obs_pass_count + rej_pass_count
    full_hit_bad_est = obs_hit_bad + rej_hit_bad_est
    full_pass_bad_est = obs_pass_bad + rej_pass_bad_est
    full_bad_est = full_hit_bad_est + full_pass_bad_est
    full_overall_bad_rate_est = safe_rate(full_bad_est, full_count)
    full_hit_bad_rate_est = safe_rate(full_hit_bad_est, full_hit_count)
    return {
        'segment': segment,
        'rule_id': rule_id,
        'reject_inference_method': method,
        # observable (actual)
        'observable_sample_count': int(obs_mask_all.sum()),
        'observable_overall_bad_rate': overall_bad_rate,
        'observable_hit_count': obs_hit_count,
        'observable_hit_bad_count': obs_hit_bad,
        'observable_hit_bad_rate': safe_rate(obs_hit_bad, obs_hit_count),
        'observable_pass_bad_rate': safe_rate(obs_pass_bad, obs_pass_count),
        # rejected (inferred)
        'rejected_sample_count': int(rej_mask_all.sum()),
        'rejected_hit_count': rej_hit_count,
        'rejected_hit_bad_count_est': rej_hit_bad_est,
        'rejected_pass_bad_count_est': rej_pass_bad_est,
        # full population
        'full_sample_count': full_count,
        'full_hit_count': full_hit_count,
        'full_hit_rate': safe_rate(full_hit_count, full_count),
        'full_pass_count': full_pass_count,
        'full_pass_rate': safe_rate(full_pass_count, full_count),
        'full_hit_bad_count_est': full_hit_bad_est,
        'full_pass_bad_count_est': full_pass_bad_est,
        'full_hit_bad_rate_est': full_hit_bad_rate_est,
        'full_pass_bad_rate_est': safe_rate(full_pass_bad_est, full_pass_count),
        'full_overall_bad_rate_est': full_overall_bad_rate_est,
        'full_lift_est': safe_rate(full_hit_bad_rate_est, full_overall_bad_rate_est),
    }


def simulate_rules_full_population_by_month(df_full, target, time_col, rule_masks,
                                             rejected_lift=1.5, segment_lift_map=None,
                                             segment_col=None):
    """Full-population variant of simulate_rules_by_month. Output: rule_simulation_full.csv."""
    rows = []
    for rule_id, mask in rule_masks.items():
        rows.append(simulate_rule_full_population(
            df_full, mask, target, rejected_lift=rejected_lift,
            segment_lift_map=segment_lift_map, segment_col=segment_col,
            rule_id=rule_id, segment='ALL'))
        if time_col and time_col in df_full.columns:
            for period, group in df_full.groupby(time_col):
                rows.append(simulate_rule_full_population(
                    group, mask.loc[group.index], target,
                    rejected_lift=rejected_lift, segment_lift_map=segment_lift_map,
                    segment_col=segment_col, rule_id=rule_id, segment=str(period)))
    return pd.DataFrame(rows)


def simulate_combined_rules(df, rule_masks, target, selected_rule_ids=None, strategy_id='S001', segment='ALL'):
    selected = selected_rule_ids or list(rule_masks.keys())
    if not selected:
        combined = pd.Series(False, index=df.index)
    else:
        combined = pd.Series(False, index=df.index)
        for rule_id in selected:
            combined = combined | rule_masks[rule_id]
    result = simulate_rule(df, combined, target, rule_id=strategy_id, segment=segment)
    result['strategy_id'] = strategy_id
    result['rule_count'] = len(selected)
    result['selected_rule_ids'] = ','.join(selected)
    return result


def optimize_strategy_rules(df, candidate_rules, rule_masks, target, max_reject_rate=0.2, max_pass_bad_rate=None):
    """Greedily select rules that maximise lift while satisfying reject-rate and pass-bad-rate constraints.

    When max_pass_bad_rate is None, defaults to baseline_bad_rate * 1.2; set it
    explicitly per business target in real use.

    Returns
    -------
    strategy_rules_df : DataFrame
        strategy_rules.csv — one row per selected rule (rule_id, action, confidence,
        rule_readable, rule_variables).
    simulation_df : DataFrame
        Simulation result after adding each rule cumulatively (strategy_comparison.csv basis).
    """
    selected = []
    sim_rows = []
    ordered = candidate_rules.sort_values(['lift', 'bad_rate'], ascending=[False, False])
    baseline_bad_rate = float(df[target].mean())
    limit_pass_bad_rate = max_pass_bad_rate if max_pass_bad_rate is not None else baseline_bad_rate * 1.2
    for _, rule in ordered.iterrows():
        trial = selected + [rule['rule_id']]
        sim = simulate_combined_rules(df, rule_masks, target, selected_rule_ids=trial, strategy_id='OPT')
        if sim['hit_rate'] <= max_reject_rate and sim['pass_bad_rate'] <= limit_pass_bad_rate:
            selected = trial
            sim_rows.append(sim)
    strategy_rows = []
    rules_map = candidate_rules.set_index('rule_id')
    for rid in selected:
        r = rules_map.loc[rid] if rid in rules_map.index else {}
        strategy_rows.append({
            'strategy_id': 'OPT',
            'rule_id': rid,
            'action': r.get('action', 'reject'),
            'confidence': r.get('confidence', ''),
            'rule_readable': r.get('rule_readable', ''),
            'rule_variables': r.get('rule_variables', r.get('feature', '')),
        })
    return pd.DataFrame(strategy_rows), pd.DataFrame(sim_rows)


def assign_confidence(train_sim, oot_sim, psi_value=None, lift_tolerance=0.2):
    train_lift = float(train_sim.get('lift', 0.0))
    oot_lift = float(oot_sim.get('lift', 0.0))
    lift_gap = abs(train_lift - oot_lift) / max(abs(train_lift), EPSILON)
    pass_bad_gap = abs(float(train_sim.get('pass_bad_rate', 0.0)) - float(oot_sim.get('pass_bad_rate', 0.0)))
    if lift_gap <= lift_tolerance and pass_bad_gap <= 0.02 and (psi_value is None or psi_value <= PSI_STABLE_THRESHOLD):
        return 'HIGH'
    if lift_gap <= 0.5 and (psi_value is None or psi_value <= PSI_WATCH_THRESHOLD):
        return 'MEDIUM'
    return 'LOW'


def simulate_rules_by_month(df, target, time_col, rule_masks):
    rows = []
    for rule_id, mask in rule_masks.items():
        rows.append(simulate_rule(df, mask, target, rule_id=rule_id, segment='ALL'))
        if time_col:
            for period, group in df.groupby(time_col):
                rows.append(simulate_rule(group, mask.loc[group.index], target, rule_id=rule_id, segment=str(period)))
    return pd.DataFrame(rows)


def simulate_rules_by_segment(df, target, segment_cols, rule_masks):
    rows = []
    for rule_id, mask in rule_masks.items():
        for segment_col in segment_cols:
            if segment_col not in df.columns:
                continue
            for segment_value, group in df.groupby(segment_col):
                rows.append(simulate_rule(group, mask.loc[group.index], target, rule_id=rule_id, segment='%s=%s' % (segment_col, segment_value)))
    return pd.DataFrame(rows)
```

## 阶段 6.1：瀑布流评估

按业务优先级顺序叠加规则，每步计算累计指标与增量命中/增量坏样本，在 train/test/OOT 上分别执行并合并输出；若某步 OOT 增量 lift 明显低于 train，须记入 `decision_log.csv` 并在 `strategy_summary.md` 说明。与阶段 6 同样要求双口径：可观测瀑布流（`build_waterfall_simulation` / `waterfall_cross_set` → `waterfall_simulation.csv`、`waterfall_comparison.csv`）必须配套全量瀑布流（`build_waterfall_simulation_full_population` → `waterfall_simulation_full.csv`，含 reject inference 的累积拒绝率与全量通过坏率）。

```python
def build_waterfall_simulation(df, ordered_rule_ids, rule_masks, target,
                               strategy_id_prefix='WF', segment='ALL'):
    """Sequential cumulative waterfall: add rules one by one, record incremental gain.

    Each row represents the combined strategy after adding one more rule.
    Extra columns: waterfall_step, added_rule_id, cumulative_rule_ids,
    incremental_hit, incremental_bad, incremental_hit_rate,
    incremental_captured_bad_rate.
    """
    rows = []
    cumulative = pd.Series(False, index=df.index)
    prev_hit = 0
    prev_bad = 0
    total_bad = int(df[target].sum())
    for step, rule_id in enumerate(ordered_rule_ids):
        if rule_id not in rule_masks:
            continue
        cumulative = cumulative | rule_masks[rule_id]
        strategy_id = '%s_S%02d_%s' % (strategy_id_prefix, step + 1, rule_id)
        sim = simulate_rule(df, cumulative, target, rule_id=strategy_id, segment=segment)
        sim['waterfall_step'] = step + 1
        sim['added_rule_id'] = rule_id
        sim['cumulative_rule_ids'] = ','.join(ordered_rule_ids[:step + 1])
        sim['incremental_hit'] = sim['hit_count'] - prev_hit
        sim['incremental_bad'] = sim['hit_bad_count'] - prev_bad
        sim['incremental_hit_rate'] = safe_rate(sim['incremental_hit'], sim['sample_count'])
        sim['incremental_captured_bad_rate'] = safe_rate(sim['incremental_bad'], total_bad)
        rows.append(sim)
        prev_hit = sim['hit_count']
        prev_bad = sim['hit_bad_count']
    return pd.DataFrame(rows)


def waterfall_cross_set(df, ordered_rule_ids, rule_masks, target, sample_type_col='sample_type'):
    """Run build_waterfall_simulation on train/test/oot and concat results.

    Output: waterfall_comparison.csv — use waterfall_step + added_rule_id + segment
    to compare incremental lift stability across sets.
    """
    frames = []
    for seg in ['train', 'test', 'oot']:
        if sample_type_col in df.columns:
            sub_df = df[df[sample_type_col] == seg]
        else:
            sub_df = df
        sub_masks = {rid: rule_masks[rid].loc[sub_df.index]
                     for rid in ordered_rule_ids if rid in rule_masks}
        wf = build_waterfall_simulation(sub_df, ordered_rule_ids, sub_masks, target, segment=seg)
        frames.append(wf)
    return pd.concat(frames, ignore_index=True)


def build_waterfall_simulation_full_population(df_full, ordered_rule_ids, rule_masks, target,
                                                rejected_lift=1.5, segment_lift_map=None,
                                                segment_col=None,
                                                strategy_id_prefix='WF_FULL', segment='ALL'):
    """Full-population waterfall: cumulative OR-add with reject inference.

    At each step k the cumulative mask covers rules 1..k; metrics come from
    simulate_rule_full_population so observable rows contribute real bad
    counts and rejected rows contribute overall_bad_rate * row_lift
    (per-segment when segment_lift_map+segment_col supplied; else
    rejected_lift, default 1.5). Incremental columns are computed on
    full_hit_count / full_hit_bad_count_est so they stay consistent with
    the full-population denominators.
    """
    rows = []
    cumulative = pd.Series(False, index=df_full.index)
    prev_hit = 0
    prev_bad_est = 0.0
    for step, rule_id in enumerate(ordered_rule_ids):
        if rule_id not in rule_masks:
            continue
        cumulative = cumulative | rule_masks[rule_id]
        strategy_id = '%s_S%02d_%s' % (strategy_id_prefix, step + 1, rule_id)
        sim = simulate_rule_full_population(
            df_full, cumulative, target,
            rejected_lift=rejected_lift, segment_lift_map=segment_lift_map,
            segment_col=segment_col, rule_id=strategy_id, segment=segment)
        sim['waterfall_step'] = step + 1
        sim['added_rule_id'] = rule_id
        sim['cumulative_rule_ids'] = ','.join(ordered_rule_ids[:step + 1])
        sim['incremental_full_hit'] = sim['full_hit_count'] - prev_hit
        sim['incremental_full_bad_est'] = sim['full_hit_bad_count_est'] - prev_bad_est
        sim['incremental_full_hit_rate'] = safe_rate(sim['incremental_full_hit'], sim['full_sample_count'])
        rows.append(sim)
        prev_hit = sim['full_hit_count']
        prev_bad_est = sim['full_hit_bad_count_est']
    return pd.DataFrame(rows)
```

## 阶段 7：总结评审与可追溯证据

```python
def build_strategy_rules_table(selected_rule_ids, rules_df, strategy_id='S001', default_action='reject'):
    """Build strategy_rules.csv: one row per rule in the final strategy."""
    rules_map = rules_df.set_index('rule_id') if len(rules_df) else pd.DataFrame()
    rows = []
    for rid in selected_rule_ids:
        r = rules_map.loc[rid] if (len(rules_map) and rid in rules_map.index) else {}
        rows.append({
            'strategy_id': strategy_id,
            'rule_id': rid,
            'action': r.get('action', default_action),
            'confidence': r.get('confidence', ''),
            'rule_readable': r.get('rule_readable', ''),
            'rule_variables': r.get('rule_variables', r.get('feature', '')),
        })
    return pd.DataFrame(rows)


def compare_strategy_simulations(before_sim, after_sim,
                                  strategy_id_before='before', strategy_id_after='after'):
    """Compare two strategy simulation dicts/rows for strategy_comparison.csv."""
    metrics = ['hit_rate', 'hit_bad_rate', 'lift', 'pass_bad_rate',
               'captured_bad_rate', 'false_reject_good_count']
    def _get(sim, key):
        if isinstance(sim, dict):
            return float(sim.get(key, 0.0))
        return float(sim[key].iloc[0]) if hasattr(sim, '__getitem__') else 0.0

    rows = []
    for m in metrics:
        bv = _get(before_sim, m)
        av = _get(after_sim, m)
        delta = av - bv
        rows.append({
            'metric': m,
            strategy_id_before: bv,
            strategy_id_after: av,
            'delta': delta,
            'relative_change': safe_rate(delta, abs(bv) + EPSILON),
        })
    return pd.DataFrame(rows)


def build_confidence_evidence(evidence_id, object_type, object_id, metric_name,
                               train_value, test_value, oot_value,
                               threshold, pass_flag, confidence, reason, source_file):
    """Build one confidence_evidence row; raises ValueError if any of train/test/oot value is None."""
    for field, val in [('train_value', train_value), ('test_value', test_value), ('oot_value', oot_value)]:
        if val is None:
            raise ValueError(
                'confidence_evidence: %s is required for traceability (evidence_id=%s). '
                'Compute the metric on all three sample sets before building evidence.' % (field, evidence_id)
            )
    return {
        'evidence_id': evidence_id,
        'object_type': object_type,
        'object_id': object_id,
        'metric_name': metric_name,
        'train_value': train_value,
        'test_value': test_value,
        'oot_value': oot_value,
        'threshold': threshold,
        'pass_flag': bool(pass_flag),
        'confidence': confidence,
        'reason': reason,
        'source_file': source_file,
    }
```

## 阶段 8：上线监控计划

上线前必须给出灰度与监控口径，不得只给离线规则结论。

```python
def build_monitoring_plan(rule_ids, rule_variables=None):
    rule_variables = rule_variables or {}
    rows = []
    metrics = [
        ('hit_rate', '规则触碰率', 'daily/monthly', 'relative_change_gt_30pct'),
        ('bad_rate', '命中坏账率', 'monthly', 'relative_change_gt_30pct'),
        ('pass_bad_rate', '通过样本坏账率', 'monthly', 'relative_change_gt_20pct'),
        ('psi', '规则相关变量PSI', 'monthly', 'psi_gt_0.25'),
        ('coverage_rate', '三方字段覆盖率', 'daily/monthly', 'relative_change_gt_20pct'),
        ('reject_rate', '策略拒绝率', 'daily/monthly', 'relative_change_gt_20pct'),
    ]
    for rule_id in rule_ids:
        for metric, meaning, frequency, alert_rule in metrics:
            rows.append({'rule_id': rule_id, 'metric': metric, 'meaning': meaning, 'frequency': frequency, 'alert_rule': alert_rule})
        for feature in rule_variables.get(rule_id, []):
            rows.append({'rule_id': rule_id, 'feature': feature, 'metric': 'missing_rate', 'meaning': '规则变量缺失率', 'frequency': 'daily/monthly', 'alert_rule': 'relative_change_gt_20pct'})
            rows.append({'rule_id': rule_id, 'feature': feature, 'metric': 'bin_psi', 'meaning': '规则变量分箱PSI', 'frequency': 'monthly', 'alert_rule': 'psi_gt_0.25'})
            rows.append({'rule_id': rule_id, 'feature': feature, 'metric': 'top1_rate', 'meaning': '规则变量TOP1占比', 'frequency': 'monthly', 'alert_rule': 'relative_change_gt_20pct'})
    return pd.DataFrame(rows)
```

## 端到端执行骨架

`run_pipeline` 串联阶段 0-8 并落盘全部交付文件，是写正式脚本时的默认入口。可按任务调整参数与阈值，但不得跳过阶段、省略产出文件或 `decision_log`。`strategy_summary.md` 由 agent 按「总结报告模板」结合各 CSV 撰写，不在此函数内自动生成。

```python
def snapshot_environment():
    import sys
    import sklearn
    info = {'python': sys.version, 'pandas': pd.__version__, 'numpy': np.__version__, 'sklearn': sklearn.__version__}
    try:
        import graphviz
        info['graphviz'] = getattr(graphviz, '__version__', 'unknown')
    except Exception as exc:
        info['graphviz'] = 'IMPORT_FAILED: %s' % exc
    return info


def run_pipeline(df, target, output_dir, id_col=None, time_col=None,
                 exclude_cols=None, field_meta=None, special_values=None,
                 segment_cols=None, max_reject_rate=0.2, max_pass_bad_rate=None,
                 rejected_lift=1.5, segment_lift_map=None, segment_lift_col=None):
    """端到端骨架：串联阶段 0-8，落盘全部交付文件。

    df 为全量样本（可观测 + 历史被拒，被拒行 target 为空）。
    """
    ensure_dir(output_dir)
    out = lambda name: os.path.join(output_dir, name)
    log_path = out('decision_log.csv')

    # ---- 阶段 0：口径、环境、样本切分 ----
    save_json(snapshot_environment(), out('environment.json'))
    observable, rejected = split_observable_sample(df, target)
    validate_binary_target(observable, target)
    observable, split_log = split_samples(observable, target, time_col=time_col)
    split_log.to_csv(out('sample_split_log.csv'), index=False)
    sample_profile(observable, target, time_col).to_csv(out('sample_profile.csv'), index=False)
    feature_cols = infer_feature_cols(observable, target, id_col, time_col, exclude_cols)
    save_json({'target': target, 'id_col': id_col, 'time_col': time_col,
               'exclude_cols': sorted(set(exclude_cols or [])), 'feature_cols': feature_cols,
               'observable_count': len(observable), 'rejected_count': len(rejected),
               'rejected_lift': rejected_lift}, out('run_config.json'))
    log_decision(log_path, 'stage0', 'sample_split', 'fixed',
                 'observable=%d rejected=%d' % (len(observable), len(rejected)),
                 output_files='sample_split_log.csv,sample_profile.csv')

    # ---- 阶段 0.5：字段可得性与泄露审计 ----
    audit = audit_fields(feature_cols, field_meta)
    audit.to_csv(out('field_audit.csv'), index=False)
    audit[audit['leakage_flag']].to_csv(out('leakage_audit.csv'), index=False)
    feature_cols = audit.loc[audit['decision'] == 'keep', 'feature'].tolist()
    log_decision(log_path, 'stage0.5', 'field_audit', 'keep=%d' % len(feature_cols),
                 'dropped leakage/post-loan fields', output_files='field_audit.csv,leakage_audit.csv')

    train = get_sample(observable, label='train')

    # ---- 阶段 1：数据质量 ----
    quality = data_quality(train, feature_cols, special_values)
    quality.to_csv(out('data_quality.csv'), index=False)
    outlier_summary(train, feature_cols).to_csv(out('outlier_summary.csv'), index=False)
    feature_cols = quality.loc[(quality['is_constant'] == 0) & (quality['missing_rate'] < 0.9), 'feature'].tolist()
    log_decision(log_path, 'stage1', 'data_quality', 'keep=%d' % len(feature_cols),
                 'dropped constant / missing_rate>=0.9', output_files='data_quality.csv')

    # ---- 阶段 2：分箱、单调性、WOE/IV ----
    bin_rules = build_bin_rules(train, feature_cols, special_values=special_values)
    binned_train = apply_bin_rules(train[feature_cols], bin_rules)
    binned_train, bin_rules, merge_log = enforce_monotonic_bins(train[feature_cols], binned_train, train[target], bin_rules)
    merge_log.to_csv(out('bin_merge_log.csv'), index=False)
    save_json(bin_rules, out('bin_rules.json'))
    bin_detail, iv_summary = build_woe_iv(train, target, binned_train, feature_cols)
    bin_detail.to_csv(out('bin_detail.csv'), index=False)
    save_json(woe_rules_to_json(bin_detail), out('woe_rules.json'))
    monotonicity_check(bin_detail).to_csv(out('monotonicity_check.csv'), index=False)

    # 训练集分箱规则统一应用到可观测/全量样本（含历史被拒）
    binned_obs = apply_bin_rules(observable[feature_cols], bin_rules)
    binned_full = apply_bin_rules(df[feature_cols], bin_rules)

    # ---- 阶段 3：PSI（复用训练集分箱规则）----
    binned_test = binned_obs.loc[observable.index[observable['sample_type'] == 'test']]
    binned_oot = binned_obs.loc[observable.index[observable['sample_type'] == 'oot']]
    psi_summary, psi_detail = psi_by_bins(binned_train, binned_oot, feature_cols, binned_test)
    psi_summary.to_csv(out('psi_table.csv'), index=False)
    psi_detail.to_csv(out('bin_psi_detail.csv'), index=False)

    # ---- 阶段 4：KS/AUC、相关性、剔除汇总 ----
    woe_train = apply_woe_transform(binned_train, bin_detail)
    feature_quality_from_woe(woe_train, train[target], iv_summary).to_csv(out('feature_quality.csv'), index=False)
    corr = feature_correlation(woe_train, iv_summary)
    corr.to_csv(out('feature_correlation.csv'), index=False)
    build_feature_drop_reason(quality, audit, corr, psi_summary).to_csv(out('feature_drop_reason.csv'), index=False)

    # ---- 阶段 5：决策树规则挖掘 ----
    categorical_cols = [c for c in feature_cols if bin_rules[c]['type'] == 'categorical']
    encoded_train, mappings = label_encode_bins(binned_train, categorical_cols=categorical_cols)
    tree = fit_rule_tree(encoded_train, train[target])
    tree_rules = score_tree_rules_with_action(
        extract_tree_single_rules(tree, list(encoded_train.columns), train[target], mappings))
    tree_rules.to_csv(out('decision_tree_rules.csv'), index=False)
    render_tree_graphviz(tree, list(encoded_train.columns), train[target], out('decision_tree'))
    encoded_full = apply_label_encode(binned_full, mappings)
    tree_masks_full = build_rule_masks(encoded_full, tree_rules)

    # ---- 阶段 5.1：单变量规则挖掘与跨集评估 ----
    sv_rules = extract_single_var_rules(train, binned_train, target, feature_cols, bin_detail)
    sv_rules.to_csv(out('single_rule_candidates.csv'), index=False)
    evaluate_single_var_rules_cross_set(observable, binned_obs, sv_rules, target).to_csv(
        out('single_var_rule_eval.csv'), index=False)
    sv_candidates = filter_rule_candidates(sv_rules)
    sv_masks_full = build_bin_masks(binned_full, sv_candidates)

    all_masks_full = dict(tree_masks_full)
    all_masks_full.update(sv_masks_full)
    obs_masks = {rid: m.loc[observable.index] for rid, m in all_masks_full.items()}
    rule_overlap_matrix(obs_masks).to_csv(out('rule_overlap_matrix.csv'), index=False)

    # ---- 阶段 5.2：多规则组合挖掘 ----
    candidate_ids = (tree_rules.loc[tree_rules['action'] != 'pass_observe', 'rule_id'].tolist()
                     + sv_candidates['rule_id'].tolist())
    mine_rule_combinations(observable, candidate_ids, obs_masks, target).to_csv(
        out('rule_combination_candidates.csv'), index=False)

    # ---- 阶段 6：策略制定与双口径模拟 ----
    candidates = pd.concat([tree_rules, sv_candidates], ignore_index=True)
    candidates = candidates[candidates['rule_id'].isin(candidate_ids)]
    train_masks = {rid: m.loc[train.index] for rid, m in all_masks_full.items()}
    strategy_rules, _ = optimize_strategy_rules(train, candidates, train_masks, target,
                                                max_reject_rate=max_reject_rate,
                                                max_pass_bad_rate=max_pass_bad_rate)
    strategy_rules.to_csv(out('strategy_rules.csv'), index=False)
    selected_ids = strategy_rules['rule_id'].tolist()
    selected_obs = {rid: obs_masks[rid] for rid in selected_ids}
    selected_full = {rid: all_masks_full[rid] for rid in selected_ids}
    log_decision(log_path, 'stage6', 'strategy', 'selected=%d' % len(selected_ids),
                 'greedy under reject-rate/pass-bad-rate constraints', output_files='strategy_rules.csv')

    rule_sim_rows = []
    strategy_sims = {}
    for seg in ['train', 'test', 'oot']:
        seg_df = observable[observable['sample_type'] == seg]
        for rid in selected_ids:
            rule_sim_rows.append(simulate_rule(seg_df, obs_masks[rid].loc[seg_df.index], target,
                                               rule_id=rid, segment=seg))
        seg_masks = {rid: selected_obs[rid].loc[seg_df.index] for rid in selected_ids}
        strategy_sims[seg] = simulate_combined_rules(seg_df, seg_masks, target,
                                                     selected_rule_ids=selected_ids, segment=seg)
    pd.DataFrame(rule_sim_rows).to_csv(out('rule_simulation.csv'), index=False)
    pd.DataFrame(list(strategy_sims.values())).to_csv(out('strategy_level_simulation.csv'), index=False)
    simulate_rules_by_month(observable, target, time_col, selected_obs).to_csv(
        out('monthly_rule_simulation.csv'), index=False)
    simulate_rules_by_segment(observable, target, segment_cols or [], selected_obs).to_csv(
        out('segment_rule_simulation.csv'), index=False)
    simulate_rules_full_population_by_month(
        df, target, time_col, selected_full, rejected_lift=rejected_lift,
        segment_lift_map=segment_lift_map, segment_col=segment_lift_col).to_csv(
        out('rule_simulation_full.csv'), index=False)
    baseline = simulate_combined_rules(observable, selected_obs, target, selected_rule_ids=[],
                                       strategy_id='baseline')
    after = simulate_combined_rules(observable, selected_obs, target,
                                    selected_rule_ids=selected_ids, strategy_id='strategy')
    compare_strategy_simulations(baseline, after, 'baseline', 'strategy').to_csv(
        out('strategy_comparison.csv'), index=False)

    # ---- 阶段 6.1：瀑布流（可观测 + 全量）----
    build_waterfall_simulation(observable, selected_ids, selected_obs, target).to_csv(
        out('waterfall_simulation.csv'), index=False)
    waterfall_cross_set(observable, selected_ids, selected_obs, target).to_csv(
        out('waterfall_comparison.csv'), index=False)
    build_waterfall_simulation_full_population(
        df, selected_ids, selected_full, target, rejected_lift=rejected_lift,
        segment_lift_map=segment_lift_map, segment_col=segment_lift_col).to_csv(
        out('waterfall_simulation_full.csv'), index=False)

    # ---- 阶段 7：置信证据 ----
    sim_df = pd.DataFrame(rule_sim_rows)
    psi_map = dict(zip(psi_summary['feature'], psi_summary['train_oot_psi']))
    rules_map = candidates.set_index('rule_id')
    evidence_rows = []
    for i, rid in enumerate(selected_ids):
        seg_sims = {seg: sim_df[(sim_df['rule_id'] == rid) & (sim_df['segment'] == seg)].iloc[0]
                    for seg in ['train', 'test', 'oot']}
        rule_vars = str(rules_map.loc[rid].get('rule_variables', '')).split(',')
        rule_psi = max([psi_map.get(v, 0.0) for v in rule_vars if v] or [0.0])
        confidence = assign_confidence(seg_sims['train'], seg_sims['oot'], psi_value=rule_psi)
        evidence_rows.append(build_confidence_evidence(
            'EV%05d' % (i + 1), 'rule', rid, 'lift',
            float(seg_sims['train']['lift']), float(seg_sims['test']['lift']),
            float(seg_sims['oot']['lift']),
            threshold=1.5, pass_flag=float(seg_sims['oot']['lift']) >= 1.5,
            confidence=confidence, reason='cross-set lift with max member-variable PSI=%.4f' % rule_psi,
            source_file='rule_simulation.csv'))
    pd.DataFrame(evidence_rows).to_csv(out('confidence_evidence.csv'), index=False)
    log_decision(log_path, 'stage7', 'evidence', 'built', 'one lift evidence per selected rule',
                 output_files='confidence_evidence.csv')

    # ---- 阶段 8：监控计划 ----
    rule_variables = {rid: str(rules_map.loc[rid].get('rule_variables', '')).split(',')
                      for rid in selected_ids if rid in rules_map.index}
    build_monitoring_plan(selected_ids, rule_variables).to_csv(out('monitoring_plan.csv'), index=False)

    return {'feature_cols': feature_cols, 'bin_rules': bin_rules, 'bin_detail': bin_detail,
            'candidates': candidates, 'strategy_rules': strategy_rules,
            'selected_rule_ids': selected_ids, 'rule_masks_full': all_masks_full,
            'strategy_sims': strategy_sims, 'evidence': pd.DataFrame(evidence_rows)}
```

## 总结报告模板

`strategy_summary.md` 必须包含：

1. 样本口径：时间窗、样本数、坏账定义、坏账率、排除字段。
2. 字段审计结论：字段可得性、泄露字段、不可稳定供应字段、剔除原因。
3. 数据质量结论：可用变量数、剔除变量数、主要剔除原因。
4. 变量有效性：TOP 变量、IV/KS/AUC、稳定性、单调性、泄露排查。
5. 单变量候选规则：规则条数、通过 `filter_rule_candidates` 后留存数量、train/test/OOT lift 方向一致性；不稳定规则须注明不建议入策略原因。
6. 多规则组合候选：TOP 组合规则、联合命中率/坏账率/lift；说明是否优于同覆盖的单规则。
7. 决策树候选规则：规则条数、强拒绝/审核/观察数量、置信等级分布、规则重叠情况。
8. 瀑布流评估：各步骤增量命中率/增量坏样本捕获率，train vs OOT 对比；说明边际收益递减点和建议截断步骤。
9. 策略模拟：单规则和策略级拒绝率、通过率、命中坏样本占比、通过样本坏账率变化、按月和分层稳定性。
10. 上线建议：建议上线、灰度、观察或废弃；必须引用 `rule_id` 和 `evidence_id`。
11. 监控计划：上线后命中率、坏账率、通过坏账率、PSI、覆盖率、拒绝率的监控频率和预警阈值。
12. 风险提示：样本偏差、变量含义不确定、跨期波动、客群/渠道差异、合规风险；若无分层字段须注明无法分层验证的限制。

## 最终交付清单

推荐输出目录：

```text
run_config.json
environment.json
sample_profile.csv
sample_split_log.csv
field_audit.csv
leakage_audit.csv
data_quality.csv
outlier_summary.csv
feature_quality.csv
feature_drop_reason.csv
bin_rules.json
bin_detail.csv
woe_rules.json
monotonicity_check.csv
bin_merge_log.csv
psi_table.csv
bin_psi_detail.csv
feature_correlation.csv
decision_tree.dot
decision_tree.png
decision_tree_rules.csv
single_rule_candidates.csv
single_var_rule_eval.csv
rule_combination_candidates.csv
rule_overlap_matrix.csv
strategy_rules.csv
rule_simulation.csv
rule_simulation_full.csv
strategy_level_simulation.csv
monthly_rule_simulation.csv
segment_rule_simulation.csv
strategy_comparison.csv
waterfall_simulation.csv
waterfall_simulation_full.csv
waterfall_comparison.csv
confidence_evidence.csv
decision_log.csv
monitoring_plan.csv
strategy_summary.md
```

## 禁止事项

- 泄露与样本口径：不得使用贷后字段、结果字段、人工审批结论等泄露变量；不得把 `target` 为空的样本（历史被拒/无表现）混入变量评估、WOE/IV、KS/AUC、PSI、决策树挖掘，必须先用 `split_observable_sample` 隔离。
- 规则制定门槛：不得只凭 IV、单期坏账率或单个 lift 制定拒绝规则；不得上线样本占比过小、坏样本数过少、跨期不稳定的强拒绝规则；不得跳过 `evaluate_single_var_rules_cross_set` 跨集评估直接进入组合挖掘，不稳定的单变量规则不得进入组合候选。
- 口径一致性：不得对 train/OOT 分别重新分箱后计算 PSI，必须复用训练集分箱规则；不得在 test/OOT 上重新调用 `label_encode_bins`，必须用训练集 `mappings` 通过 `apply_label_encode` 统一编码；不得用 WOE 数值作为业务规则表达式，决策树规则必须能还原为分箱标签或业务区间。
- 双口径模拟：不得只输出可观测样本的 `rule_simulation.csv`/`waterfall_simulation.csv` 而省略对应的 `*_full.csv`（含 reject inference，未提示字段/分层时默认 `lift=1.5`）；瀑布流必须逐步记录 `incremental_hit`、`incremental_bad`、`incremental_captured_bad_rate`，不得只给最终步骤结论。
- 可追溯交付：不得隐藏剔除原因、调箱原因、规则阈值来源或模拟不利结果；不得在 `confidence_evidence.csv` 留空 `train_value`/`test_value`/`oot_value` 任意一列；不得在未完成字段泄露审计、OOT/按月验证、分层模拟和监控计划时给出上线建议。
- 决策树输出：不得只输出树图片而不输出单规则表；图中节点不得缺失正负样本数、触碰率、坏比例或 lift，且须按 `bad_rate/overall_bad_rate` 着色；节点 label 中的 `\n` 必须以单反斜杠写入 `.dot`，不得二次转义。
- 不得依赖 toad。
