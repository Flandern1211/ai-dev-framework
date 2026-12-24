# AI 开发通用规范

面向个人开发者与 AI Agent 的轻量开发规范：默认轻档，按风险升级，以可执行验证替代过程性文档。

## 权威入口

- [AGENTS.md](AGENTS.md)：给模型（Agent）的约束与指导，使其可以更好地开发——操作边界、授权、安全、流程和完成判定。行为规则（授权、决定门、验证独立性、状态机）集中在 AGENTS.md。
- `SPEC.md`（产品项目建立）：产品基线、AC、架构与系统设计，由产品项目用 [SPEC 模板](templates/SPEC.md) 生成，并用 [变更记录模板](templates/CHANGELOG.md) 建立 `CHANGELOG.md`；本框架仓库只提供模板，不含根目录 SPEC/CHANGELOG。
- [TASK.md](TASK.md)：任务状态、档位、依赖、提交和证据入口。
- [project-conventions.md](project-conventions.md)：测试、凭据、Git、证据和工具细则；运行决策包与部署执行见其第 8 节。

文件权威与冲突处理见 [AGENTS.md 第 1.1 节](AGENTS.md#11-文件权威)。

分层：`AGENTS.md` 是跨项目通用的行为规范，不随项目变化；`project-conventions.md` 是工程细则（测试、凭据、Git、证据、工具与部署的操作约定），各项目可按自身实际情况与 owner 习惯制定，但不得削弱 `AGENTS.md` 的通用规则。

## 采用

1. 将 `AGENTS.md`、`project-conventions.md`、`TASK.md` 放入产品仓库根目录，并用 `templates/` 建立 `SPEC.md`、`CHANGELOG.md`（四个权威入口之一的 `SPEC.md` 由 [SPEC 模板](templates/SPEC.md) 生成）。
2. 在 `SPEC.md` 中记录产品基线、范围与 AC；完整档使用 [任务模板](templates/TASK-full.md)。
3. 承担运行责任且需要保留操作知识时使用 [RUNBOOK 模板](templates/RUNBOOK.md)；已有手册则沿用。
4. 具体案例见 [纸面走查](examples/walkthrough.md)。README 和示例不是权威正文。
5. 可选：安装 `scripts/check-commit-msg.sh` 为 `commit-msg` 钩子。

## 初始化到新项目（Agent 执行指引）

Agent 被要求把本框架初始化到一个产品仓库时，按以下步骤执行；每步完成后向用户报告结果，拿不准的先问再写。

1. **确认前提**：确认目标仓库的 git 状态干净、目标分支正确；确认用户是要全新初始化还是已有旧文档需要迁移（迁移时先读旧文档，作为事实来源，不直接覆盖）。
2. **复制通用层**：将本仓库的 `AGENTS.md`、`project-conventions.md`、`TASK.md` 复制到目标仓库根目录；`AGENTS.md` 原样保留，不改写任何条文。
3. **裁剪 project-conventions.md**：`pc` 按目标项目实际情况改写——填好第 2 节工程入口表（真实的静态检查/测试/构建/集成命令），第 6.1 节分支规则写实际分支约定；涉及技术栈、架构、目录、模块边界的内容**不写进 pc**，指向 SPEC.md。
4. **生成 SPEC.md**：用 [SPEC 模板](templates/SPEC.md) 填写产品基线——技术栈、架构边界、数据模型、AC。已有项目的现状如实记录（含技术债与占位项），不虚构未实现的命令或能力。同时用 [变更记录模板](templates/CHANGELOG.md) 建立 `CHANGELOG.md`。
5. **处理 PRD 与 API 契约**：按 `AGENTS.md` 第 2.1 节，在同一轮分别向用户确认 PRD 与 API 契约是新建、沿用、不单设还是不适用；已明确的记录决定，未答复的标「待确认」，不视为不需要。
6. **填写 TASK.md**：登记初始化本身为一个任务（记录档位与证据），后续任务按 `AGENTS.md` 第 2 节流程进入。
7. **收尾核对**：全仓检查无指向本框架仓库的相对链接残留（`AGENTS.md` 内部互链保留）；向用户报告放置了哪些文件、pc 裁剪了哪些内容、SPEC 中哪些项待补，并提示之后任务按 `AGENTS.md` 流程执行。
8. **可选**：安装 `scripts/check-commit-msg.sh` 为 `commit-msg` 钩子；承担运行责任的项目用 [RUNBOOK 模板](templates/RUNBOOK.md) 建立 RUNBOOK。

