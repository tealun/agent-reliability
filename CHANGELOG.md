# Changelog

## 仓库基建 — 2026-12-28（不升版本）

- 新增 `scripts/build_package.py`：单技能 WorkBuddy 包构建脚本（校验 SKILL.md 的 WorkBuddy 字段与包规范，构建扁平包 dist/agent-reliability-<版本>.zip）。
- 新增 `docs/workbuddy-rules.md`：WorkBuddy 上架规则对照表单技能版，改写自 Tealun-Dev-PDCA 的同名文档。
- 新增 `.github/workflows/release.yml`：推送 `v*` tag 时自动校验、构建，并把 zip 附到 GitHub Release。
- WorkBuddy 包改由仓库构建：今后发版推 tag 出 Release 附包，不再手工打包上传。
- SKILL.md 补齐 WorkBuddy 字段（display_name、display_name_en、description_zh、description_en、examples_zh、examples_en、category），原有字段保留；本地目录补 README.md，包内容口径与 2026-12-27 已交付的 agent-reliability.zip 清单对齐（SKILL.md + README.md）。

## agent-reliability 1.0.0 — 2026-12-27

- 首版发布：Agent 可靠性架构 11 条（合同、运行时、记忆、循环、任务图、失败打回、恢复对账、独立验收、人的决策点、经测试的改进、最小完整系统），每条带可执行口径、检查清单与常见失败形态。
- 已推 GitHub tealun/agent-reliability 并上线开发主页；WorkBuddy 包 agent-reliability.zip 与安装说明已放 Drive「设计技能包」。
