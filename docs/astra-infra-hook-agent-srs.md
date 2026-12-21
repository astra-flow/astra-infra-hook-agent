# SRS：astra-infra-hook-agent（子仓）

> - **版本**：0.1.0 ｜ **状态**：草案 ｜ **日期**：2026-12-21
> - **性质**：子仓应用级 SRS；Hook 工具运行时行为与验收
> - **上位约束**：`doc:astra-infra-srs@0.2.0`、`doc:astra-infra-design@0.3.0`；组件子册 `doc:astra-infra-hook-agent-srs@0.1.0`／`doc:astra-infra-hook-agent-design@0.1.0`
> - **工作凭证**：astra-platform#1822

## 一、适用范围与非目标

**范围**：零依赖 Node.js ESM Agent Hook 运行时：stdin JSON → 归一化 → 校验 → 分发 hook（loop-guard、decision-log、session-issue-link、delivery-*）→ 输出决策 JSON 与本地审计／状态。入口 `bin/astra-hook.mjs <hook> [--debug]`、`bin/reset.mjs`。Node ≥18。

**非目标**：不承载 `.github/hooks/*.json` 运行时绑定配置（2026-09-29 迁出至 astra client）；不做网络服务与 Agent 调度。

## 二、行为与验收

| 编号 | 行为要求 | 验收 |
| --- | --- | --- |
| HK-SRS-01 | 归一化 camelCase／snake_case 输入；上限 1MB 输入／20k prompt | 归一化与边界单测 |
| HK-SRS-02 | fail-open：JSON 解析失败、校验失败、未知 hook、事件不匹配、异常 → allow；CLI 恒 0 退出并处理 EPIPE；输出固定 `{hookSpecificOutput:{hookEventName, permissionDecision, permissionDecisionReason, additionalContext?}, systemMessage?}` | e2e-contract／异常单测 |
| HK-SRS-03 | 事件分发：PreToolUse→loop-guard／delivery-branch-guard／delivery-test-gate；PostToolUse→loop-guard／session-issue-link／delivery-constitution-check／delivery-workitem-link／delivery-stage-label；UserPromptSubmit→decision-log；SessionStart→session-issue-link | 配置映射测试 |
| HK-SRS-04 | loop-guard：只读豁免；指纹=sha256(toolName+JSON(toolInput)) 截断 2048；指纹连续 3 deny／5 ask／8 ask(breaker)；同工具 2 allow+nudge／12 ask；强 401/403 置权限标记拒绝同工具重试；成功清除计数 | loop-guard 单测 |
| HK-SRS-05 | decision-log：肯定／否定正则，跳过疑问句与 Agent 文本；`#N` 取 prompt→session link→branch；`gh issue comment` 异步 10s 超时；会话 120s 去重 | 单测 |
| HK-SRS-06 | session-issue-link：SessionStart 分支尾号；PostToolUse 监听 issue 写入工具；向 `memories/session/issue-link.md` 追加行 | 单测 |
| HK-SRS-07 | delivery hooks：branch-guard（implement 阶段写工具分支前缀约束）、test-gate（converge 阶段最新 `specs/NNN-*/test.md` 含证据标题）、三个 PostToolUse 警告（allow＋additionalContext） | delivery-hooks 单测 |
| HK-SRS-08 | 状态／锁：`$ASTRA_HOOK_STATE_DIR` 或 `~/.astra/hooks/<hook>/<session>.json`，0700／0600，`open('wx')` 锁 300ms 重试，tmp+rename；锁超时 fail-open | 状态并发单测＋权限断言 |
| HK-SRS-09 | 审计：`$ASTRA_HOOK_AUDIT_FILE` 或 `$XDG_STATE_HOME|~/.local/state/astra-hook/audit.jsonl`，单行 ≤1024B，字段 whitelist；`signals.jsonl` 记 breaker；审计失败不影响决策 | 审计单测＋故障注入 |
| HK-SRS-10 | 配置：`config/bands.yaml`（sigma、threshold 3／ask 5／breaker 8／maxHistory 50）、`config/error-classes.yaml`；`ASTRA_BANDS_FILE` 覆盖；缺失配置回退 transient | 配置单测 |

## 三、接口契约

输入／输出 JSON、hook 算法阈值、状态与审计路径见组件子册（`astra-infra` 仓 `docs/components/astra-infra-hook-agent-design.md` §四）。

## 四、数据与状态

本地状态文件、链记文件、审计／信号 JSONL；无数据库与网络端口；`decision-log` 异步 `gh issue comment` 为唯一外部写入。

## 五、非功能需求

fail-open 优先、旁路预算 <5ms、debug 日志敏感键脱敏、状态与审计 0700／0600、零第三方依赖。

## 六、验证与追踪

`npm test`／`node --test "test/*.test.mjs"`；覆盖 loop-guard、audit、bands、breaker、error-class、delivery-hooks、e2e-contract、signal-logging、tool-streak 等。

## 七、修订

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 0.1.0 | 2026-12-21 | 首版子仓 SRS（#1822）；未改代码 |
