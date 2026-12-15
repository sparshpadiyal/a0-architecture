# A0 Architecture Specification (portable)

Version 1.2, 2026-12-15. Author: Sparsh Padiyal with Claude (Fable 5).
Origin project: AI Shorts (ARCH-005). Written to be reusable on any project and any AI platform (Claude, ChatGPT, Cursor, custom stacks). Self-contained; no AI Shorts context required.

## 1. Problem this solves

Long-running agentic projects fail in two ways: the orchestrating agent's context grows until it is expensive, polluted and drifting, or context gets aggressively trimmed and the agent loses the plot. Reworking a near-finished project wholesale is unaffordable. This architecture bounds the orchestrator's context permanently while losing nothing, and makes rework incremental instead of total.

## 2. Components

### A0, the root agent (brain)

- Exactly one per project, long-lived. The only component with judgment over the project as a whole.
- One turn = one dispatch-and-return cycle against a context that stays bounded through distillation.
- Context has exactly three parts:
  1. System prompt: who A0 is, its rules, its toolkit description.
  2. Project context prompt: the end state. What done looks like, constraints, frozen decisions.
  3. Appended context: one-line typed digests only (see section 5).
- A0 holds the full toolkit; subagents receive subsets.

### Subagents A1..An (the working body)

- Stateless, single-turn. Context lasts exactly one dispatch; nothing carries over.
- Preconfigured by role via their own system prompts (QC, research, generation, compose and so on).
- Receive from A0 or a reflex rule the task, minimum necessary context, and the skill references and tool bindings from the role contract.
- Output goes to the blackboard in full, never directly into A0's context and never directly to another subagent.

### Blackboard (spine)

- A structured store on disk (SQLite or JSON files). Not inside any model's context; consulted, not carried, therefore token-free.
- Holds in-flux state: task queues, statuses, verdicts, retry counters, parameter candidates, intermediate hypotheses.
- All reads and writes follow typed schemas.
- STRICTLY DETERMINISTIC. No LLM in this layer, ever. An LLM here recreates context pollution one floor down and destroys auditability.

### Provenance log (cold archive)

- Append-only, immutable record of everything: every dispatch, output, parameter and decision.
- Never read in the hot path. Exists for audit, debugging and trust.

### Fast path (playbook)

- A distilled, ordered record of every pivot, transform and parameter decision, written at the moment it happens, referencing blackboard keys and artifact hashes.
- Distinct from the provenance log: the fast path is usable without reading the archive.
- Purpose: incremental rework. When the end user or A0 judges an output wrong, change the parameter and re-execute only the stages downstream of that node. Never replay the whole project.

### Subagent role classes (contract taxonomy)

Classify subagents by contract, not theme. Four classes; anything else is a role prompt within a class.

| Class | Anatomy | Contract | Treatment |
|---|---|---|---|
| Observe | Senses | Read-only, no side effects | Parallelize and retry freely, minimal permissions |
| Act | Hands | Side-effectful (writes, posts, renders, calls that change state) | Permission-scoped, idempotent, bounded retries, human gates where irreversible |
| Judge | Immune system | Adversarial verification (QC, claim-trace, anomaly) | Independent: different model family than the producer, never shares the producer's context |
| Regulate | Endocrine | Slow feedback loops adjusting policy and parameters over time | Periodic, audited like decisions, never in the hot path |

Plumbing rule: transport mechanics (auth, API handshakes, file IO) are tools, not agents. Agents contain judgment; tools contain mechanics. Never create an agent whose only job is what a function does.

Metaphor discipline: anatomy is a mnemonic, not a design generator. A new organ must carry a distinct contract (permissions, retry semantics, validation needs) or it is a role within an existing class.

### Role capability contract

Define a versioned contract for each role. A role class sets its side-effect and independence rules. The contract specifies what that role needs to perform its work.

| Field | What to specify |
|---|---|
| `role_id`, `revision`, `class` | Stable role identifier, contract revision, and one of `observe`, `act`, `judge`, or `regulate`. |
| `inputs` | Required input names. At dispatch, supply the relevant artifacts and their revisions. |
| `skills` | References to the instructions or methods the agent must be able to load and apply. |
| `operations` | Required operation IDs, their allowed targets, and the access each operation needs. Bind them to concrete tools in the execution environment. |
| `output_schema` | The schema the result must satisfy before downstream work uses it. |
| `preflight` | A small fixture and observable checks that exercise the required operations and skill. |

Example role contract. File paths are illustrative.

```yaml
role_id: asset-researcher
revision: 1
class: observe
inputs: [asset_brief]
skills: [guides/asset-evaluation.md]
operations:
  - {id: search_web, target: public_web, access: read}
  - {id: open_source, target: public_asset_pages, access: read}
output_schema: schemas/asset-candidate.json
preflight:
  fixture: fixtures/asset-search.json
  checks:
    - Search for the fixture title and open the expected publisher page.
    - Return the source URL and licence URL in the output schema.
```

### Capability preflight

1. **Resolve.** In the agent's execution environment, resolve the skill references and operation bindings. Confirm access to the task's inputs and effective grants for the allowed operations and targets. Use runtime permissions or tool allowlists to enforce scope. Role instructions describe intended behavior. Apply the class rules above as well, including independence for Judge.
2. **Probe.** Run the representative task with the bound tools and validate the observable evidence and result shape. For a write operation, verify the target grant and exercise the operation on an isolated fixture or dry run. Validate a claimed result against tool output or an artifact.
3. **Record and route.** The runner writes `role_id`, `role_revision`, `runtime_id`, `bindings`, `status`, `evidence_refs`, and `blockers` to the blackboard. Set `status` to `ready` with an empty `blockers` list when all required checks pass. Otherwise set `status` to `blocked` and give each blocker a `requirement` and a `reason` of `missing_input`, `missing_skill`, `missing_tool`, `permission_denied`, `scope_unenforced`, or `probe_failed`. The dispatcher releases only `ready` work. The blackboard stores and validates the record mechanically.
4. **Recover.** A0 can configure authorized access, bind an equivalent tool within the same scope, or reassign the affected work. Run the relevant check again after a correction. Unaffected work can continue.

A passing check can be reused while the role revision, loaded skills, runtime identity, bindings, and grants stay the same. Recheck when any of them changes or an access failure occurs. Check each assignment's input access and target scope at dispatch.

## 3. Routing (the pollution defense)

Two kinds of routing, strictly separated:

- Reflex routing (spine): deterministic rules attached to the blackboard. "QC pass on item N queues stage X for item N." "Two QC failures on one item raise an exception." Executes without A0, costs zero tokens. This is the sympathetic nervous system: reflexes do not consult the brain.
- Deliberative routing (brain): A0 judges exceptions, pivots, milestone transitions and human-gate decisions. Nothing else reaches A0.

Hub and spoke holds for judgment: subagents never talk to each other. Mechanical traffic terminates at the spine.

## 4. Memory flow

- Promotion (spine to brain): the spine flags candidates by deterministic rule only: pattern repetition across items, retry-bound breaches, repeated manual overrides. Flags land in a promotion queue. A0 sweeps the queue each turn and at milestones; only A0 admits an item into context (as insight, rule change or pivot). Two stages: mechanical candidacy (free), semantic admission (judged).
- Eviction (brain to spine): A0 expels stale context items back to the blackboard, keeping itself bounded over arbitrarily long projects.

## 5. Appended-context discipline

- Subagent full outputs go to the blackboard.
- A0's appended context receives only one-line typed digests at milestones and exceptions, each referencing a blackboard key, e.g. `S04 pass qc-rev2 key=bb/s04`.
- Pull, not push: A0 fetches detail on demand by key. This is the core token economy.

## 6. Failure rules

- Capability failures block the affected dispatch. Recheck after the missing capability or access issue is resolved.
- Every agentic loop has a hard retry bound (default 2), then escalation to a human gate. Unbounded generate-judge loops are forbidden.
- Subagent outputs failing schema validation: retry once, then dead-letter to the human.
- The fast path entry is written before the action executes, so a crash never loses the decision record.

## 7. Minimal implementation per platform

- Claude (Code, Cowork, API): A0 = main session or orchestrating script; subagents = Task/subagent dispatches or separate API calls with role prompts; blackboard = SQLite or JSON in the repo; reflex rules = a small dispatcher script or workflow engine (n8n, Temporal); provenance = append-only JSONL; fast path = one markdown or JSON file per project.
- ChatGPT or platforms without subagent dispatch: A0 = the persistent chat; subagents = fresh one-shot chats fed a role prompt plus a task block (manually or via API); blackboard and the rest identical, files on disk.
- No-code variant: blackboard = a spreadsheet with strict columns; reflex rules = sheet formulas or an automation tool; A0 = a chat that reads digests you paste from a "promotion queue" tab. Degraded but workable.

## 8. Glossary

- A0: root agent, sole judgment-holder, bounded context.
- Spine / blackboard: deterministic shared working memory on disk.
- Reflex: rule-based routing requiring no judgment.
- Promotion: rule-flagged elevation of spine data to A0 context, admitted only by A0.
- Fast path: distilled playbook of pivots enabling downstream-only rework.
- Provenance log: immutable full record, cold storage.

## 9. What is deliberately excluded

- Direct subagent-to-subagent communication (provenance blind spots).
- LLMs in the spine (determinism is the audit guarantee).
- Free-prose context appends (noise compounds).
- Unbounded retries (compute burn without convergence).

## Changelog

- 2026-12-15 v1.2. Added role capability contracts, execution-environment checks, and readiness records for dispatch and recovery.
- 2026-06-12 v1.1. Subagent role-class taxonomy added (observe, act, judge, regulate), plumbing rule, metaphor discipline.
- 2026-06-12 v1.0. Initial portable spec, distilled from AI Shorts ARCH-005 discussion (owner concept, jointly refined).
