# 工业模型自进化系统（A/B/C 漂移流）

> 🏆 **第二届北京市大学生“人工智能+”创新大赛一等奖**
>
> 中国科学院大学 · 雁栖湖 harness

本仓库是**第二届北京 AI 竞赛**的参赛实现。

本项目实现一个由大模型(Qwen3.8 27B)驱动的工业机器学习模型持续优化系统：每一轮由 agent 读取历史记录、写出训练计划，宿主独立训练并测量候选，agent 再根据实测结果选择 artifact、决定是否上线或回滚。系统面向三个工业机器学习任务（A 气体识别、B 轴承 RUL、C 涡扇 RUL）。

## 快速开始

```powershell
python -m tools.prepare_inputs          # 从 _archive/vendor/ 解包官方数据到 inputs/（不进 git）
python -m unittest discover -s tests    # 运行测试套件
python -m tools.run_local_harness --datasets A --rounds 10 --strategy experience-seeded --fast-measure --output _tmp/run-a
python -m tools.show_trace --run _tmp/run-a
python -m tools.trace_audit --run _tmp/run-a --require-monitor
python -m tools.export_trace --run _tmp/run-a --output results/published/run-a
python -m tools.log_swanlab --mode offline --round-curves --results _tmp/run-a
python -m tools.log_final_curves --mode offline --root _tmp/run-a
python -m tools.render_dashboard --run _tmp/run-a --output _archive/dashboard/index.html
```

赛方通过 PyTRiO 提供 LLM API；也可通过环境变量配置 key 和其他兼容模型。

## 十轮控制策略

系统不预设固定的训练配方。每轮 agent 基于历史计划、宿主测量和阶段指标提出候选；宿主执行、独立测量并复核。候选未通过验证或上线判定时，系统保留已验证的 artifact，并记录理由。

每轮记录读到的历史、提示词、模型返回、训练配置、宿主独立测量、阶段指标、告警与归因、上线判定、回滚和成本。所有记录均可回放和审计。

**计划边界**：每轮候选数量有上限；训练计划经过 schema 校验、范围钳制和配置去重。模型输出异常时使用有界重试和确定性回退。

**稳定性复核**：候选与同轮 parent、基线参考和阶段指标共同比较；候选退化时保留 parent 或回退到已验证的 artifact。

**漂移处理**：系统记录公开 train/validation 投影的指纹和行数，只做同轮比较；投影变化时评估短程适配候选并复核阶段稳定性。计划去重同时考虑配置、数据指纹和父模型。

**记忆**：memory v2 记录阶段日志、近期决策和投影变化时间线；模型输入经去重和长度控制，prompt、返回和记忆快照均可审计。

## 可观测性

- `trace.jsonl` 记录 `round / data.fingerprint / agent.plan / agent.decision / train.job / host.measure / monitor.stage / drift.alarm / diagnose.attribution / recovery.action / deploy.check / gate.check / memory.snapshot / rollback / cost.summary`。
- `tools/show_trace.py` 渲染每轮时间线和阶段/告警/恢复/成本汇总。
- `tools/trace_audit.py` 输出截断、非法解析、回退、重复配置、阶段指标、告警/回滚与成本，`--require-monitor` 可强制要求漂移闭环记录。
- `tools/export_trace.py` 把一次运行落成可审计的 trace bundle（完整 span、逐轮决策、阶段/恢复/成本报告、选中曲线、manifest sha256），文件选型见 [docs/trace-files.md](docs/trace-files.md)。
- `tools/render_dashboard.py` 生成自包含 HTML 看板：SwanLab 风格折线图（selected / worst stage / baseline）、no-valley、每轮可展开的 system/user prompt 与模型返回。
- `tools/log_swanlab.py --round-curves` 与 `tools/log_final_curves.py` 把选中 checkpoint 的轮次曲线与逐 epoch 曲线写入 SwanLab；保留全部实际训练 epoch（checkpoint 仍按最佳 epoch/EMA 选择）。
- 历史记录通过 SDK 的 `history_ids` 真正读取，不是自报。

## 公开验证结果

以下为最近一次 10 轮 campaign 的**公开验证**结果（最终选中 artifact；不代表平台隐藏评测分数）：

| 数据集 | 静态基线 | 最终选中（公开验证） | 说明 |
|---|---|---|---|
| A 气体六类（Macro-F1） | 0.7140 | **0.9192** | 最终 artifact 经公开验证与阶段稳定性复核 |
| B 轴承 RUL（RMSE 分钟） | 681.16 | **246.50** | 最终 artifact 经分阶段续训与稳定性复核；MAE 181.60 |
| C 涡扇 RUL（RMSE 循环） | 52.87 | **46.45** | 最终 artifact 经分阶段验证后保留；MAE 32.61 |

三个 10 轮 campaign 均完整完成，trace 记录了数据指纹、阶段指标、告警和恢复动作。

## 镜像

| | |
|---|---|
| 镜像 | `rsi-industrial-model-loop:20261125-v7.1` |
| build id | `CONTEST_BUILD_ID=20261125-v7.1` |
| image id | `sha256:b081d66e73d4e26ce67f541b5cfdd2f866c4fad3ab9c19bd34db4ad923f7df95` |
| tar | `deploy/image/rsi-industrial-model-loop-20261125-v7.1.tar` |
| tar sha256 | `0B91FB5FCC45334E4EF916025E527A0E0A29AF7FAE4FB32A80A8762A8AA624CA` |

镜像与 manifest 的完整说明见 [deploy/image/manifest.json](deploy/image/manifest.json)；v6 tar 归档在 `_archive/image/`。

## 模型选择：4B / 27B

B/C 上两种规模表现接近，但 A 上 4B 的结果波动更大，27B 的跨阶段表现更稳定。因此交付版本使用 **27B**；4B 仅保留为对照实验。

## 目录

```
app/            agent 控制器、训练器、监控、trace、经验建议
tools/          本地宿主、trace 查看/审计、评测工具
inputs/         官方公开数据（train/validation）与 baseline
tests/          单元测试
docs/           对外说明（提交说明、trace schema）
results/        本地 campaign 结果
```

## 合规说明

- 运行期只使用官方 `public/train.jsonl` 与 `public/validation.jsonl`；不读取平台未公开的评测数据，也不把外部数据打包进镜像。
- 所有训练、测量、决策记录都在 trace/实验记录中可追溯；重复运行使用固定 seed。
- 更详细的系统设计、实验分析与复现命令见 [docs/提交说明.md](docs/提交说明.md)。
