# AI 开发通用规范

面向个人开发者与 AI Agent 的轻量开发规范：默认轻档，按风险升级，以可执行验证替代过程性文档。

## 权威入口

- [AGENTS.md](AGENTS.md)：操作边界、授权、安全、流程和完成判定。行为规则（授权、决定门、验证独立性、状态机）集中在 AGENTS.md。
- `SPEC.md`（产品项目建立）：产品基线、AC、架构与系统设计，由产品项目用 [SPEC 模板](templates/SPEC.md) 生成，并用 [变更记录模板](templates/CHANGELOG.md) 建立 `CHANGELOG.md`；本框架仓库只提供模板，不含根目录 SPEC/CHANGELOG。
- [TASK.md](TASK.md)：任务状态、档位、依赖、提交和证据入口。
- [project-conventions.md](project-conventions.md)：测试、凭据、Git、证据和工具细则；运行决策包与部署执行见其第 8 节。

文件权威与冲突处理见 [AGENTS.md 第 1.1 节](AGENTS.md#11-文件权威)。

分层：`AGENTS.md` 是跨项目通用的行为规范，不随项目变化；`project-conventions.md` 由各项目按自身实际情况制定，项目间不通用，也不得削弱 `AGENTS.md` 的通用规则。

## 采用

1. 将 `AGENTS.md`、`project-conventions.md`、`TASK.md` 放入产品仓库根目录，并用 `templates/` 建立 `SPEC.md`、`CHANGELOG.md`（四个权威入口之一的 `SPEC.md` 由 [SPEC 模板](templates/SPEC.md) 生成）。
2. 在 `SPEC.md` 中记录产品基线、范围与 AC；完整档使用 [任务模板](templates/TASK-full.md)。
3. 承担运行责任且需要保留操作知识时使用 [RUNBOOK 模板](templates/RUNBOOK.md)；已有手册则沿用。
4. 具体案例见 [纸面走查](examples/walkthrough.md)。README 和示例不是权威正文。
5. 可选：安装 `scripts/check-commit-msg.sh` 为 `commit-msg` 钩子。
