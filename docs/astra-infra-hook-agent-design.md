# Design：astra-infra-hook-agent（子仓）

> - **版本**：0.1.0 ｜ **状态**：草案 ｜ **日期**：2026-12-21
> - **性质**：子仓应用级 Design；hook-agent 4+1 视图、模块、事件与运行约束
> - **上位约束**：`doc:astra-infra-design@0.3.0`、`doc:astra-infra-srs@0.2.0`；组件子册 `doc:astra-infra-hook-agent-srs@0.1.0`／`doc:astra-infra-hook-agent-design@0.1.0`
> - **配套 SRS**：[`astra-infra-hook-agent-srs.md`](astra-infra-hook-agent-srs.md) 0.1.0
> - **工作凭证**：astra-platform#1822

## 一、定位与边界

VS Code、Claude Code 等 Agent 运行时的统一 Hook 执行器（命令 hook：stdin JSON → 决策 JSON）。运行时自身 fail-open；静态 hook 绑定配置不归本仓。

## 二、场景视图（进程）

```text
bin/astra-hook.mjs <hook> ← stdin JSON
  → runtime.mjs: parse → normalize → validate → dispatch → hooks → audit
  → stdout 决策 JSON（allow/deny/ask + reason + additionalContext?）
```

## 三、逻辑与开发视图

| 模块 | 路径 | 职责 |
| --- | --- | --- |
| 入口 | `bin/astra-hook.mjs`、`bin/reset.mjs` | 参数、EPIPE、退出码 |
| 运行时 | `src/runtime.mjs` | 链式执行、fail-open、debug 脱敏 |
| 库 | `src/lib/{normalize,validate,decision,state,config,audit,error-class,session-link}.mjs` | 归一化、校验、决策、状态／锁、配置、审计、错误分类、链记 |
| Hooks | `src/hooks/*.mjs` | loop-guard、decision-log、session-issue-link、delivery-* |
| 配置 | `config/bands.yaml`、`config/error-classes.yaml` | 阈值与错误分类 |

## 四、接口与数据契约

事件映射、输入／输出结构、阈值、状态／审计路径与字段见 `astra-infra` 仓 `docs/components/astra-infra-hook-agent-design.md` §四。

## 五、数据与存储

全部本地文件：状态 JSON（0700／0600）、`memories/session/issue-link.md`、`audit.jsonl`、`signals.jsonl`；无数据库。

## 六、部署与运行约束

- Node ≥18（ESM，仅内置模块）；作为 git submodule 初始化；`bin/astra-hook.mjs` 需可执行。
- 未初始化 submodule 时 command 指向空目录，VS Code 侧 fail-closed（预期保护）。
- 无常驻进程与端口；测试命令 `npm test`。

## 七、风险与未决

README 仅列 3 个 hook（实际 9 个）文档漂移；审计读取 `output.reason` 而决策字段为 `permissionDecisionReason`；锁超时牺牲互斥；链记无锁无去重；test-gate 仅检查标题存在。

## 八、修订

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 0.1.0 | 2026-12-21 | 首版子仓 Design（#1822）；未改代码 |
