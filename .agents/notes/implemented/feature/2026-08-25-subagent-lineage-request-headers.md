# Agent Note: Subagent lineage on DeepSeek requests

Status: implemented

English | [中文](2026-08-25-subagent-lineage-request-headers.zh.md)

## Problem

A subagent child runs as its own session with its own id, and every DeepSeek request already names its session in `x-deepseek-harness-session-id`. A host in the request path (an observability or routing gateway) therefore sees a delegation tree as unrelated sessions: the child's calls cannot be folded under the top-level conversation, its cost is not attributed to the task that delegated it, and a skill learned from the parent's traffic never sees the child's work. The lineage exists — `SessionHeader.parentSession` and `delegationDepth` are persisted — but nothing puts it on the wire.

## Decision

The native `llm-deepseek` adapter sends two more request-identity headers when the session store is mounted and the request's session has a parent: `x-deepseek-harness-parent-session-id` with the immediate parent's id, and `x-deepseek-harness-root-session-id` with the top-level session's id when every ancestor is live in `ctx.sessions`. The plugin resolves lineage through the optional `sessions` seam the same way it resolves `credentials` and `attachments`: absent seam, unknown session, or a top-level session sends nothing; an ancestor missing from the store or a lineage that loops omits the root header rather than naming a wrong one. `DeepSeekAdapterOptions.resolveLineage` is the injection point; `SessionLineage` is the resolved value.

The headers are transport metadata: they never enter the request body, the session log, or model-visible content, and they carry only ids the same process already sends for the sessions themselves.

## Consequences

A host can reconstruct a delegation tree from headers alone: the root id names the conversation, the session id names the child's own multi-turn thread (stable across the child's compaction), and the parent id preserves nesting. `@deepseek-ai/dsh-llm-deepseek` gains a type-only dependency on `@deepseek-ai/dsh-session` for the `ctx.sessions` augmentation. The pi-ai adapter is unchanged: pi-ai maps `sessionId` to session-affinity headers only for catalog vendors that declare them, so a hand-declared route still sends no lineage.

## Alternatives considered

- **Stamping lineage on `GenerateOptions` from the agent loop.** Rejected because the loop already stamps `sessionId` and the adapter can resolve everything else from the store; widening the request vocabulary for one transport-only fact would touch every adapter and the loop's documented request contract.
- **A single header naming only the root.** Rejected because nested delegation needs the parent to be re-established, and a deployment whose ancestor sessions are not all live could not compute the root at all — the parent is the fact that is always resolvable.
- **Resolving lineage in the host from the child's first message.** Rejected because the delegated prompt is not a stable key: the host would join on content it also stores for other purposes, and a resumed or compacted child would no longer match.
