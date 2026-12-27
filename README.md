# Agent 可靠性架构（agent-reliability）

让 AI Agent 不用人盯着也能可靠干活的工作架构：合同、运行时、记忆、循环、任务图、失败打回、恢复对账、独立验收、人的决策点、经测试的改进、最小完整系统，共 11 条。每条给出可执行口径、检查清单与常见失败形态。

- 适用：搭建或改造任何 Agent 工作流（编程、运维、内容、数据处理等），也适用于审计现有 Agent 流程缺什么。
- 触发词：Agent 可靠性、让 Agent 独立干活、Agent 工作流、任务合同、恢复对账、验收设计、Agent 架构审计。
- 版本：1.0.0
- 安装：WorkBuddy 包由本仓库构建——推送 `v<版本>` tag 后，GitHub Release 附 `dist/agent-reliability-<版本>.zip`（扁平结构，根目录即 SKILL.md）。构建与校验细节见 `docs/workbuddy-rules.md` 与 `scripts/build_package.py`。
