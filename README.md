# A0 Architecture

A context-bounded root-agent architecture for long-running agentic AI projects. One long-lived root agent (the brain) with a permanently bounded context, stateless single-turn subagents in four contract classes (observe, act, judge, regulate), a deterministic blackboard layer (the spine) carrying all in-flux state token-free, an immutable provenance log and a distilled fast path enabling incremental rework instead of full replays.

Platform-agnostic: implementable on Claude, ChatGPT, Cursor or custom stacks. See `SPEC.md` for the full specification including per-platform implementation notes.

## Why

Long agentic projects die one of two deaths: the orchestrator's context bloats until it is expensive and drifting, or it gets trimmed until the agent loses the plot. And reworking a near-finished project wholesale is unaffordable. This design bounds the brain forever, stores flux in a deterministic spine and makes rework downstream-only.

## Quickstart

1. Read `SPEC.md` sections 1 and 2 (ten minutes).
2. Pick your platform mapping from section 7.
3. Start with one A0, one observe subagent, one judge subagent and a JSON-file blackboard. Grow only when a new role carries a distinct contract (section 2, role classes).
4. Define each role's tools, skills, scope, and expected output in a [role capability contract](SPEC.md#role-capability-contract). Run its [capability preflight](SPEC.md#capability-preflight) in the agent's environment before routing work.

## Status

v1.2, spec stage. First reference implementation planned as a render-QC loop miniature (image pipeline QC with bounded retries).

## Author

Sparsh Padiyal, with Claude (Anthropic) as design collaborator. 2026.
