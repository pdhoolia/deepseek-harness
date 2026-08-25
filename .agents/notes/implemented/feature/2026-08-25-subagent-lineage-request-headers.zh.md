# Agent Note: DeepSeek 请求上的 subagent 谱系

Status: implemented

[English](2026-08-25-subagent-lineage-request-headers.md) | 中文

## Problem

subagent 子会话以自己的会话 id 独立运行，而每个 DeepSeek 请求已经通过 `x-deepseek-harness-session-id` 声明其会话。因此位于请求路径上的宿主（可观测性或路由 gateway）只能把一棵委派树看作彼此无关的会话：子会话的调用无法折叠到顶层会话之下，其成本不会归入发起委派的任务，从父会话流量学到的技能也看不到子会话的工作。谱系本身是存在的——`SessionHeader.parentSession` 与 `delegationDepth` 已被持久化——但没有任何环节把它放到线路上。

## Decision

当会话存储已挂载且请求所属会话存在父会话时，原生 `llm-deepseek` 适配器再发送两个请求身份标头：`x-deepseek-harness-parent-session-id` 携带直接父会话的 id；当所有祖先会话都在 `ctx.sessions` 中存活时，`x-deepseek-harness-root-session-id` 携带顶层会话的 id。插件通过可选的 `sessions` seam 解析谱系，方式与解析 `credentials` 和 `attachments` 相同：seam 缺失、会话未知或会话为顶层时不发送任何谱系标头；祖先缺失于存储或谱系成环时省略 root 标头，而不是给出错误的值。`DeepSeekAdapterOptions.resolveLineage` 是注入点；`SessionLineage` 是解析结果。

这些标头是传输元数据：它们不进入请求正文、会话日志或模型可见内容，只携带同一进程已经为这些会话本身发送的 id。

## Consequences

宿主仅凭标头即可重建委派树：root id 命名会话，session id 命名子会话自己的多轮线程（在子会话压缩后仍保持稳定），parent id 保留嵌套关系。`@deepseek-ai/dsh-llm-deepseek` 新增对 `@deepseek-ai/dsh-session` 的仅类型依赖，用于 `ctx.sessions` 的类型扩展。pi-ai 适配器保持不变：pi-ai 只为声明了会话亲和标头的目录厂商映射 `sessionId`，因此手工声明的路由仍不发送谱系。

## Alternatives considered

- **由 agent loop 在 `GenerateOptions` 上标记谱系。** 拒绝，因为 loop 已经标记了 `sessionId`，适配器可以从存储中解析其余内容；为一个仅传输层的事实扩大请求词汇会波及每个适配器以及 loop 已记录的请求约定。
- **只用一个标头命名 root。** 拒绝，因为嵌套委派需要 parent 才能重建，而祖先会话未全部存活的部署根本无法计算 root——parent 才是始终可解析的事实。
- **由宿主根据子会话的首条消息推断谱系。** 拒绝，因为委派提示不是稳定的键：宿主要在它为其他目的存储的内容上做连接，且恢复或压缩后的子会话将不再匹配。
