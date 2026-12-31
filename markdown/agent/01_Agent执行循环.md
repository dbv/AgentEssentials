# 智能体执行循环（Agent Loop / Runtime）

> **一句话定位（DSH）**：执行循环本身是一个可替换的插件（`dsh-agent-loop`），它只做“认领输入、组装、请求模型、执行工具、写日志”，其余行为通过事件扩展点挂接。

## DeepSeek Harness（DSH）实现

以下内容只描述 DSH 的做法（源码 commit `c66d0951`），其他智能体的实现可能不同。

### DSH 核心机制

#### 两级边界：turn 与 step

- **step**：一次模型请求，加上这次回复所要求的全部工具调用。
- **turn**：零个或多个 step。在认领第一条输入之前开启，在“不再欠任何工作”时关闭。
- `turn/*`、`step/*` 是写入会话日志的持久事件；`agent/*` 是进程内的实时扩展点，不落盘。

#### 驱动器与状态机

- 默认实现类是 `ReactLoopAgent`。内部相位为 `idle`、`maintenance`（如手动压缩这类 turn 之间的任务）、`running`。
- 对外的 `agent.status` 只有 `idle` 和 `running`，`maintenance` 也表现为 `idle`；变化时发 `agent/status`。
- 驱动器是两层循环：外层“只要 `turn()` 返回还有待处理输入就开下一个 turn”，内层在一个 turn 内逐个执行 step。

#### 扩展点

| 事件 | 模式 | 用途 |
|---|---|---|
| `agent/pre-step` | waterfall | 接受、改写或拒绝认领到的消息（`enter` / `reject`） |
| `agent/request` | waterfall | 已标记 deprecated；可调采样等参数，不能换 provider、model 或 reasoning effort |
| `llm/stream` | waterfall | 包裹实际的模型流式调用 |
| `agent/request-finish` | waterfall | 一次请求尝试结束后决定是否 `retry` |
| `agent/turn-stopping` | serial | turn 即将自然结束时的最后检查点，没有 `next()` |
| `agent/assistant-stream` | emit | 进程内的流式帧 `start` / `chunk` / `end` |

waterfall 监听器必须调用 `next()` 向下委托，除非有意短路。

### DSH 执行流程

```text
turn/start
  认领：全部 next-step 输入 + 一条 next-turn 消息
  固定模型选择；捕获 ToolStep（本步可见工具）；组装系统提示词
  agent/pre-step  -> reject（turn 以 blocked 结束） | enter(messages)
    首步且 messages 为空 -> turn 以 completed 结束，不发请求
  step/start
    agent/request -> prepareCall（绑定适配器）
    写 system/message、user/message、request/header、request/context
    从日志派生并冻结历史 -> llm/stream
    agent/request-finish -> retry 则在同一 step 内重发
    写 assistant/message
    tool/call -> 执行 -> tool/result
  step/end
  工具结果需要回传，或 next-step 收件箱非空 -> 认领 next-step -> 下一步
  agent/turn-stopping（仅当准备收尾且 next-step 为空）
    监听器此时注入了 next-step 输入 -> 继续下一步
turn/end
```

#### 一个 step 怎么结束

| 模型回复 | 结果 |
|---|---|
| 没有工具调用 | turn 准备以 `completed` 结束 |
| finish 为 `max-tokens` | 不执行工具；本 turn 记为 `max-tokens`，之后正常完成的 step 不会把它改回 `completed` |
| 有工具调用 | 执行批次后继续下一步 |
| 工具声明 `concludeTurn()` | 视为完成，但已排队的 next-step 输入仍会让循环继续 |
| `error` / `aborted` 且无人重试 | 抛出 `LlmError`，turn 以 `error` 或 `aborted` 结束 |

### DSH 底层原理与设计取舍

#### 请求从日志派生

每次请求由 `header.config`、`session.deriveMessages()`、`header.tools` 拼成，请求对象没有独立的 `system` 字段（系统提示词是历史中的 `system/message`）。原则是“模型可见即已记录”，因此回放、恢复、fork 能重建同样的输入。

#### 提交时机靠后

系统提示词和用户消息要等 `agent/request` 与 `prepareCall()` 两个异步阶段都通过后才写入日志。在这之前取消，不会在历史里留下半套输入。

#### 重试不重做准备

重试复用本步的组装结果、`ToolStep` 和模型选择，不重跑 `agent/pre-step`，也不重复写用户消息；只刷新运行时事实。若中间发生过压缩，则追加系统头重建。

#### 取消保留可见文本

流式过程中取消时，已经交付给用户的内容会写成 `interrupted: true` 的 `assistant/message`，使下一次请求与用户看到的一致。没有任何内容时只记 `assistant/attempt`。

#### 没有内置轮次预算

循环不限制一个 turn 的 step 数。需要限制时，由插件在现有扩展点上 `cancel`。

#### 行为靠插件而非改循环

重试（`dsh-llm-retry`）、压缩、超时、重复提醒、Goal 自动续跑都挂在事件上。改循环本身要同步更新仓库的 `docs/architecture.md`。

### DSH 关键代码位置

| 路径 | 职责 |
|---|---|
| `packages/core/agent-loop/src/agent.ts` | `ReactLoopAgent`：turn/step 状态机、请求构造、取消 |
| `packages/core/agent-loop/src/index.ts` | 插件入口、配置、创建与恢复 Agent |
| `packages/core/agent-loop/src/inbox.ts` | 收件箱与认领 |
| `packages/core/agent-loop/src/assistant-stream.ts` | 一次请求尝试的流式帧与落盘结算 |
| `packages/core/agent/src/runtime-types.ts` | `Agent` 接口与 `agent/*` 事件声明 |
| `docs/architecture.md` | turn 流程总览 |

### DSH 易错点与面试要点

- turn 不等于“一问一答”：一个 turn 可含多个 step，也可以一个 step 都没有。
- `turn/end` 不代表落盘成功；循环在 turn 边界不等待 flush，持久性由 `dsh-session-checkpoint-policy` 在请求前、顶层工具执行前等点保证。
- turn 开始时只取一条排队的 next-turn 消息；step 之间只认领 next-step。
- 扩展或工具流水线之外抛出的异常会结束当前 turn，但不会毁掉 Agent，之后仍可唤醒。
- 换模型应使用 `agent.model.select()`，在 `agent/request` 里换会直接报错。
- 默认并行工具上限 `maxParallelToolCalls` 为 10，设为 1 即串行。
