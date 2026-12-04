# Möbius

**让你的 AI Agent 像一个团队一样工作，而你始终掌握决定权。**

面向 Coding Harness 的轻量协作层，以软件架构与工程变更治理为内核，目标采用本地优先的设计。

[English](README.md) · [产品与技术设计](docs/30-LIGHTWEIGHT-COLLABORATION-DESIGN.md) · [总架构](docs/20-MOBIUS-MASTER-ARCHITECTURE-v1.md) · [路线图](ROADMAP.md) · [MIT](LICENSE)

> **当前状态：Pre-alpha。** 仓库目前实现的是初步 Python Architecture Gate。下述轻量界面、实时额度、跨 Harness 群聊、项目进度、共享记忆和自适应推理均为规划能力，尚未交付。

## 三个组件，一个极简工作区

```text
╭──────────────────────────────────────────────────────╮
│ Codex 78%    Claude 42%    其他 Harness —             │
╰──────────────────────────────────────────────────────╯
  项目 / Sprint 003           ███████░░░ 72% 已验收
  ──────────────────────────────────────────────────────
  Codex     API 对接已完成，请求审查。
  Claude    @Codex 发现一处依赖边界问题。
  Möbius    FIX · 架构检查未通过
  你        @Codex 修复后重新提交验收证据。
  ──────────────────────────────────────────────────────
  向 Agent 群组发送消息…                        @  发送
```

*概念示意：额度、对话和接入对象均非真实运行结果。*

- **Harness Capsule（额度胶囊）**：一条小胶囊展示已连接 Harness 报告的用量、剩余额度和可用状态；保留数据来源、更新时间与未知状态。
- **Project Progress（项目进度）**：一条基于验收证据的进度条。按需展开任务、阻塞原因与验收证据。
- **Agent Group Chat（Agent 群聊）**：类似熟悉的群聊体验，跨 Harness 的 Agent 可以互相通信、提问、协作、请求审查及委派受限任务；人类随时可介入、暂停。

不重做 IDE，不做庞大的项目管理平台，不要求用户迁移原有开发环境。

## 默认智能化

**Adaptive Reasoning（自适应推理）**：目标是在支持的执行轮次边界，根据复杂度、工程风险、验证反馈、额度预算及 Harness 能力自动调节推理强度，必要时升级，完成后停止；用户仍可覆盖设置和限定预算。

**Shared Memory（共享记忆）**：让获得授权的 Agent 共享相关工程知识及可追溯上下文，而非无差别复制全部对话。各原生 Harness 保留自身执行能力。

## 前端极简，后端严谨

Möbius 治理的核心对象是一次工程 **Change**，而不是 Agent。单 Agent、多 Agent、人类或混合团队执行同一类 Change，都适用相同治理规则。

| 平面 | 职责 |
|---|---|
| Governance | 变更准入、范围、门禁、权限、精确 SHA 合并授权 |
| Architecture | 版本化架构契约、结构检查、架构漂移 |
| Runtime | Harness 接入、会话、消息、额度与推理能力 |
| Evidence | 可复现的验证事实、发现与进度证据 |
| Repository | Git / Worktree / PR / CI 与精确仓库状态 |
| Knowledge | 有范围约束的共享上下文、ADR、失败经验及项目历史 |

胶囊、进度条和群聊是上述平面的交互投影，不是新的权限来源。

坚持 Codex-first, not Codex-only。Claude Code 等其他 Harness 接入需要逐一验证能力。Orca 是候选可选执行后端，不是强制依赖；T3 Code 是交互设计参考，尚无已实现的集成。

## 为什么还需要工程治理？

测试通过不代表架构健康。Möbius 旨在发现非法依赖、失控的可变状态、导入时副作用和架构退化。

```text
Change → 计划门禁 → 执行 → 证据 → 架构差分
       → 审查 → PASS / FIX / BLOCK → 授权合并
```

Agent 负责执行，Evidence 支撑审查，最终权限保持明确。群聊中的承诺、测试通过均不等于合并授权。

## 体验当前实现

需要 Python 3.11+。克隆本仓库后运行：

```sh
python -m pip install -e .
mobius gate . --contract ARCHITECTURE.toml
```

目前 CLI 静态扫描 Python 源码并生成结构化报告。初步规则覆盖配置中禁止的导入前缀、模块级 list/dict/set 字面量、部分直接顶层调用及文件行数阈值，尚不是完整依赖、安全或架构分析器。

开发与测试：

```sh
python -m pip install -e ".[dev]"
python -m pytest
```

## 路线图

| 里程碑 | 目标 |
|---|---|
| 基础内核 | 完善 Architecture Gate、基线快照和架构差分 |
| 受治理执行 | Codex-first Change 闭环、持久化证据与会话范围 |
| 轻量协作 | 两种 Harness 群聊、额度胶囊、验收进度和共享上下文 |
| 自适应推理 | 能力感知、额度预算、反馈调度与对照实验 |
| 仓库治理 | CI / PR、精确 SHA 授权、审计与安全扩展 |

完整依赖和验收条件见[路线图](ROADMAP.md)及[文档索引](docs/INDEX.md)。

## 产品原则

轻量优先、保留原生工作流、自动化机械动作但不转移权限、按需展开细节、以证据展示进度与真实额度。没有明确用户收益的新功能，不应增加默认操作负担。

## License

[MIT](LICENSE)。
