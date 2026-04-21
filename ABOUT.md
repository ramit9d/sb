# Second Brain — Capabilities

> A persistent, parallel, multi-persona thinking system. Not a chatbot.

---

## The pitch, in four paragraphs

Most "AI assistants" are chat windows with amnesia. You open one, type, close it, and your context evaporates. Come back tomorrow and you're starting from zero.

**Second Brain (`sb`) is different in kind, not degree.** It runs as a background daemon on your machine. It keeps a real memory on disk — searchable by keyword and by meaning, organised by project and persona, tagged and timestamped. It understands that you are *multiple people* at different times of the day — terse engineer at 10 AM, polished consultant at 2 PM, reflective journaller at 11 PM — and holds those personas as a hierarchy so they inherit automatically into every context without you having to repeat yourself.

More importantly, it runs **many agents in parallel**. On a typical laptop the daemon can execute 100's agents , a group of agents run  their own persona chain, and their own scope in the shared memory vault. Scheduled jobs fire on clocks. Dreamers think in the background, surfacing duplicates, proposing promotions, flagging gaps. All of it writes back to the same memory, correctly tagged, so what the system learns in one place compounds into every other place where it's relevant.

The  **big goals are not single tasks; they are groups of coordinated work contexts.** When you decompose a migration, a launch, a book, a client engagement, or a research project into a cluster of work contexts — each with its own persona, its own agents, its own scheduled and dreaming workers — and let the system coordinate them through inheritance (bubble down) and promotion (bubble up), you get something that doesn't exist in any chat window: a brain that scales with the size of what you're trying to accomplish.

---

## 1. The core idea — groups of work contexts

A work context (WC) is a scoped workspace: a folder with a description, notes, artifacts, a memory scope, a persona inherited from a parent, and optionally attached agents and scheduled jobs. Any meaningful goal decomposes naturally into a cluster of them.

### A single goal, a group of contexts

Take "ship the Q2 database migration." As one monolithic task it's intractable. As a group of work contexts it becomes:

```
                 ┌────────────────────────────────────────┐
                 │  q2-migration  (the goal-root WC)      │
                 │  stakeholders, SLO, timeline, budget   │
                 └──────────────────┬─────────────────────┘
                                    │ parents
         ┌──────────┬────────────┬──┴────────┬─────────────┐
         │          │            │           │             │
         ▼          ▼            ▼           ▼             ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐
   │research │ │design   │ │impl-svc │ │rehearse │ │comms-       │
   │prior art│ │ADR log  │ │A + svc B│ │staging  │ │stakeholders │
   └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────────┘
         │          │            │           │             │
         └──────────┴──────┬─────┴───────────┴─────────────┘
                           │
                           │ all 6 WCs share the vault;
                           │ each memory write is tagged
                           │ by the WC it came from.
                           ▼
                  ┌──────────────────┐
                  │  Memory vault    │
                  │  (HNSW + graph)  │
                  └──────────────────┘
```

Each child WC:

- Inherits persona, tone, autonomy, risk stance from the goal-root (and from professional/personal above it).
- Holds its own narrow scope — research has reading notes, design has decision records, impl has file paths and PR links, rehearsal has test logs, comms has stakeholder drafts.
- Has its own agents dispatched under it, its own scheduled jobs, its own dreamers watching it.
- Writes memory tagged to its scope — so a `/mem search` from the goal-root can see everything, while a search from `impl-svc-a` defaults to only its own.

### Why this shape wins

A chat window would try to hold all of this in one conversation and fail — either context overflows, or it confuses service A with service B, or it applies the wrong tone to a stakeholder update. A single-agent system would have one memory bucket and no way to search a specific facet. A pipeline-only tool would be rigid — you can't reorder phases, re-run just one piece, or parallelise.

Groups of work contexts give you:

- **Parallelism** — all six WCs can have agents running simultaneously.
- **Focus** — when you activate `impl-svc-a`, you see only what matters for that piece.
- **Observability** — `/wc chain impl-svc-a` shows exactly what it inherits; `/ps` shows what's running; the audit timeline shows every activation, note, and fire.
- **Composition** — facts promoted from a child bubble up to the goal-root, where they're visible to every sibling.
- **Longevity** — the goal-root becomes a living document of the whole initiative, not a Slack thread that gets buried.

The rest of this doc shows the mechanisms that make this pattern work.

---

## 2. Bubble DOWN and bubble UP

Two directions of information flow coordinate a WC group. Neither requires manual synchronisation.

### Bubble DOWN — inheritance

When you activate any WC in the group, the runtime walks the parent chain up to the root and composes the persona the agent will see.

```
  leaf WC           intermediate WC       root WC
 (impl-svc-a)   →   (q2-migration)    →  (professional)   →   (personal)

      │                   │                    │                    │
      │                   │                    │                    │
  adds focus          adds SLO +           adds autonomy         adds tone,
  files for           stakeholder           "never push          risk stance,
  this service        constraints            without review"      voice

                          RESOLVED (first-hit-wins) at dispatch time

  ┌──────────────────────────────────────────────────────────────────┐
  │                                                                  │
  │   Agent sees:                                                    │
  │   - tone from personal                                           │
  │   - autonomy from professional                                   │
  │   - SLO + stakeholders from q2-migration                         │
  │   - focus list from impl-svc-a                                   │
  │                                                                  │
  │   One assembled prompt. No copy-paste.                           │
  │                                                                  │
  └──────────────────────────────────────────────────────────────────┘
```

Files like `character/persona.md`, `character/tone.md`, `character/autonomy.md` resolve **first-hit-wins** — the most specific version wins. Files like `focus/*.md` and `skills/active.md` are **additive** — contributions from every level merge into a union. This matches intent: you don't want projects to override who you are, but you do want them to add their own concerns.

The chain is hard-capped at 8 levels (`SBA_WC_HIER_DEPTH`). Assimilation rendering — for when you want the full resolved persona document — is capped at 5 levels of priority (`SBA_WC_ASSIMILATE_MAX_DEPTH`).

### Bubble UP — promotion

Discoveries flow the other way. When a child WC learns something broadly applicable, the fact is promoted to a higher level so siblings and future projects inherit it for free.

```
  Discovery inside impl-svc-a:
    "Our codebase convention: snake_case for all identifiers."

          │
          │ observed by a dreamer (memory_curator or promotion_watcher),
          │ which notices the same fact was referenced in 3 other WCs
          │
          ▼
  Proposal queued at .sb/dreams/proposals/:
    {
      "kind": "promote",
      "from": "impl-svc-a",
      "to":   "professional",
      "fact": "Codebase convention: snake_case identifiers.",
      "confidence": 0.84
    }

          │
          │ operator reviews with `/dream list`, approves with
          │ `/dream approve <id>`  (or it auto-applies above threshold)
          │
          ▼
  Fact re-tagged to #work:professional.

          │
          │ henceforth, every descendant of professional
          │ (current and future) inherits it via vault queries.
          │
          ▼
  Siblings (impl-svc-b, rehearse, …) now search and retrieve it
  as part of their own context.
```

Bubble-up has three actual mechanisms:

1. **Dreamer proposals** — autonomous, confidence-scored (see §5d).
2. **Manual promotion** — you `/wc use <parent>` and `/mem write …`, then optionally drop a stale tag.
3. **Overlay file move** — for persona/focus overlays, just `mv` the file up the folder tree.

The first is the one that makes the system feel alive over months. The system actually learns patterns in your work, not because it was programmed to, but because dreamers keep watching and proposing.

### Why both directions matter

Bubble DOWN without UP gives you inheritance but no learning — a rigid ontology, where the root never updates from experience.

Bubble UP without DOWN gives you learning but no coherence — facts accumulate in the vault, but new contexts don't automatically inherit a point of view.

Together, they create a **living knowledge graph**: your personas stay consistent across months, your specific work contexts stay scoped and focused, and the system steadily compresses what it learns into the right level of abstraction.

---

## 3. Parallelism — the math

The daemon is built to run many things concurrently. Here is exactly what runs in parallel, on what limits.

### Concurrency ceiling

| Resource | Config | Default | What it limits |
|---|---|---|---|
| Agent runs (full step-loops) | `scheduler.n_workers` | `0` = one worker per CPU core | How many agents execute concurrently |
| I/O coroutines (network + disk) | `scheduler.n_io` | `4` | How many parallel API/file calls the runtime sustains across all runs |
| Tool calls inside one agent run | `worker_plane.parallel_tool_calls` | `true` | Whether an agent can read 3 files + hit the web simultaneously |
| Dreamers | (fixed pool) | up to **12 concurrent** story dreamers | How many background thinkers run without blocking each other |
| Semantic search readers | HNSW reader-lock | unbounded reads | How many parallel `/mem search` queries can hit the vault |
| Memory writes across WCs | per-namespace writer lock | no cross-WC contention | Two writes to different WCs never block each other |

On a modern laptop , a realistic steady state is:

```
  Runs executing           ~8–16   (one per core)
  I/O coros across runs    4 sustained, bursting higher
  Tool-parallel inside     up to ~10 per run if the agent asks
  Dreamers active          1–4 typical, 12 max
  /mem search concurrency  effectively unbounded (lock-free reads)
```

### A realistic parallel moment

Here's what can be true at 11:00 AM on a Tuesday during a migration push:

```
RUN #1   researcher          live dispatch                  WC: impl-svc-a          step 2/12      0m34s
RUN #2   plan_execute        long plan, schedule-fired      WC: design              step 8/20      6m10s
RUN #3   summarizer          scheduled every 15m            WC: rehearse            step 1/3       0m12s
RUN #4   memory_curator      dreamer, event-triggered       WC: q2-migration        step 1/1       0m05s
RUN #5   promotion_watcher   dreamer, idle-triggered        WC: professional        step 1/1       0m08s
RUN #6   writer              live dispatch                  WC: comms-stakeholders  step 3/6       0m22s
RUN #7   map_reduce          long plan                      WC: research            step 15/40     12m44s
RUN #8   debate              mixture_of_experts routed      WC: design              step 4/8       2m55s
```

Eight concurrent runs. Six work contexts. Three personas active (the chain for each run resolves differently). Two dreamers. All sharing the vault through reader-writer locks. Zero context bleed, because every run's prompt assembly read the WC chain at dispatch time and every memory write tags automatically.

### Why the locks don't hurt throughput

- **Vault reads use a shared reader lock.** `/mem search` calls never wait on each other; HNSW traversal is read-only.
- **Vault writes serialise at per-namespace granularity.** Writing to `impl-svc-a` and `research` at the same instant is fully parallel.
- **Timeline is append-only JSONL.** Writers use an append path with an `O_APPEND` guarantee — no locking between WCs.
- **Dreamer proposal queue is per-dreamer.** 12 dreamers don't contend.
- **Scheduler ticks are non-blocking.** The timer walks due jobs and hands them off; agent runs happen in worker coros, not the timer thread.

The result: the throughput ceiling is your API budget and your CPU count, not a lock or a queue.

---

## 4. Capability catalog — five pillars

### a. Memory that doesn't evaporate

| Capability | What it does | Details |
|---|---|---|
| Durable vault (`.sb/vault/`) | Disk-persistent memory survives restarts and reboots. | Plain files. Back it up like any folder. |
| Namespace isolation | Each WC, each agent, each role has its own memory namespace. | ACL-enforced — see below. |
| ACL policies | Per-role, per-namespace read/write rules. | `mem_query_local`, `mem_query_global`, `mem_query_all`, `mem_write_local`, `mem_promote`. |
| Semantic search | Find memory by meaning, not just keyword. | HNSW index, 95% recall, sub-millisecond query on 100k–1M vectors. |
| Exact keyword search | Fast keyword hits. | Complements semantic. |
| Time-based recall | "What did I write this week about X?" | Time-indexed queries. |
| Knowledge graph | Edges between memory nodes, BFS traversal. | Express "A follows from B", "X contradicts Y". |
| Auto-tagging | Every write gets tagged with its active WC. | `#work:<id>`, unforgeable. |
| Promotion (`mem_promote`) | Move a memory from one namespace to another. | The bubble-up primitive. |
| Local embedding fallback | Dev/offline works without a live API. | FNV-3gram embeddings for unit tests. |

**Documented in:** [`sb/README.md` §Memory System Features](../README.md). Primitives in [`sb/include/sbmem.h`](../include/sbmem.h).

### b. Personas and contexts

| Capability | What it does | Details |
|---|---|---|
| Work contexts | Named scoped workspaces. | One folder per WC under `.sb/work_context/`. |
| Hierarchical parentage | Any WC can declare a parent. | Up to 8 levels (`SBA_WC_HIER_DEPTH`). |
| Overlay files | Persona, tone, autonomy, focus, skills, enrichments — each as its own file. | Optional. Granular override. |
| First-hit-wins resolution | Most specific file wins for personality slots. | `sba_wc_walk_file`. |
| Additive resolution | Focus and skill files union across the chain. | Concerns accumulate. |
| Assimilation | Render the whole chain as one prompt-ready document. | `sba_wc_assimilate`, 5-priority scale. |
| Reparenting + detach | Move a WC under a new parent, or freeze its inheritance. | Cycle-safe. Atomic. |
| Active-WC tracking | One WC active per session; memory writes tag it. | `/wc use <id>`. |
| Prompt injection | Active WC's `context.md` body auto-appended to agent prompts. | Capped at 40 KiB. |
| Timeline audit log | Append-only JSONL of every activation, note, artifact, fire. | `timeline.jsonl` per WC. |

**Documented in:** [daemon/02-work-context.md](daemon/02-work-context.md), [daemon/03-personal-context.md](daemon/03-personal-context.md). Primitives in [`sb/include/sba_wc.h`](../include/sba_wc.h).

### c. Agents and loops

`sb` ships a rich library of **execution shapes** — called loops — each appropriate for a different kind of task. You pick a loop by setting `loop: <name>` in an agent's `agent.md`.

**32 loops across 11 categories:**

| Category | Loops | When to pick |
|---|---|---|
| **A. Linear** | `single_shot`, `react`, `reflect`, `refine_n`, `state_machine`, `codeact` | Straight-through reasoning, one model call at a time |
| **B. Two-model** | `critique`, `architect_editor`, `evaluator_optimizer`, `retry_with_feedback` | Split roles for quality vs. speed |
| **C. Planning** | `plan_execute`, `plan_reflect`, `hierarchical` | Tasks too big for single-pass |
| **D. Multi-agent** | `orchestrate`, `debate`, `mixture_of_experts`, `fanout_merge` | Multiple perspectives or specialists |
| **E. Ensemble** | `consensus`, `tree_of_thought` | Voting, search-tree exploration |
| **F. Retrieval/memory** | `rag`, `agentic_rag`, `memory_augmented` | Answers grounded in your vault |
| **G. Routing** | `routing`, `cascade` | Dynamic agent selection, cost-quality tradeoff |
| **H. Interactive** | `hitl`, `clarify` | Human approval or ambiguity resolution |
| **I. Map-reduce** | `map_reduce` | Parallel data processing |
| **J. Web service** | `web_service` | HTTP endpoint handler |
| **K. Tool-driven** | `tool_first`, `tool_chain`, `tool_parallel` | Bias toward tool calls over reasoning |

**Full reference:** [loops.md](loops.md) with decision table at top.

**Supporting capabilities:**

| Capability | Details |
|---|---|
| Zero-code authoring | Drop a folder with `agent.md` + `system_prompt.md` + `control_fragment.md` — live at next file-watcher tick. |
| Hot-reload | kqueue/inotify picks up changes in ~300 ms. No daemon restart. |
| Dynamic agents | Agents can derive specialised child agents at runtime. |
| Team management | Parent-child agent relationships. |
| Budget tracking | Per-agent USD tracking with alerts. |
| 60+ built-in tools | File ops, memory ops, CLI, exec, embeddings, semantic search, graph ops, Gmail/Slack/Telegram/WhatsApp send, browser control, etc. |
| Custom tools | Register your own with a JSON schema. |
| Tool chaining | Sequential tool calls composed into one "tool_chain" agent step. |
| Tool parallel | Multiple tool calls in one step, concurrent. |
| Chain loops (composite agents) | Wire multiple loops together in YAML — see [chains.md](chains.md). |
| Git versioning of agents | `/agents version` — full history, diff, rollback. |

**Documented in:** [adding_agents.md](adding_agents.md), [loops.md](loops.md), [chains.md](chains.md).

### d. Background thinking

This is where `sb` stops feeling like a tool and starts feeling like a second brain.

| Capability | Details |
|---|---|
| Dream plane | Up to 12 concurrent background dreamers. |
| Story-based dreaming | Each dreamer has a narrative role (detective, editor, ethicist, futurist, curator, critic, gap-finder, …). |
| Proposal queue | Dreamers don't modify state — they propose changes to a queue. |
| Confidence scoring | Every proposal has a 0–1 confidence number. |
| Auto-apply threshold | Per-dreamer, high-confidence proposals apply without asking. |
| Three-lane approval | Memory lane (auto), Meta lane (peer sign-off), Human lane (requires `/dream approve`). |
| Self-approval ban | A dreamer cannot approve its own proposals. |
| N-of-M voting | Multi-approver consensus for sensitive changes. |
| HMAC-SHA256 audit | Tamper-detectable audit trail at `.sb/history/approver_audit.jsonl`. |
| Time-delayed auto-approval | Proposals can sit for a review window before auto-applying. |
| Cross-vault peering | Dreamers can gather facts from federated peer vaults. |
| Sharded dreamers | Parallel processing for scale. |

**Documented in:** [dreaming_agents.md](dreaming_agents.md) (1,320 lines — the full design guide).

### e. Integrations and federation

| Integration | What you can do |
|---|---|
| Gmail | OAuth2, send / poll / label, markdown→HTML templates, peer envelope signing. |
| Slack | Web API + Events, channel routing, allowlist enforcement. |
| Telegram | Bot API, long-poll receiver, rate-limited. |
| WhatsApp | Cloud API adapter. |
| Browser (CDP) | Chrome DevTools Protocol over WebSocket for scripted navigation, form fill, scrape. |
| Webhook receiver | Plain HTTP receiver for external callbacks. |
| MCP servers | Model Context Protocol client integration. |
| 9P2000 federation | Expose your local vault as a filesystem; mount remote vaults read-only. |
| Peer registry | `.sb/peers.md` defines known peers for cross-vault fact gathering. |
| Rate limiting | Token-bucket per route, burst-capacity aware. |
| Retry queue | Persistent JSONL-backed queue survives restarts. |
| Cross-target routing | Tell an agent "send via Slack, fall back to email." |

**Documented in:** [`sb/README.md` §IO Router Plane, §Federation Plane](../README.md).

---

## 5. Three worked scenarios

Each scenario shows a **big goal** decomposed into a **group of work contexts**, coordinated through bubble-down and bubble-up, executed with parallel agents.

### Scenario A — Shipping a major engineering feature

**Goal:** Ship a payments service redesign in one quarter. Cross-service, stakeholder-heavy, compliance-sensitive.

**WC group:**

```
payments-redesign  (goal-root, parent=professional)
├── research             — competitive landscape, prior art
├── design               — ADRs, API contracts, schema diffs
├── impl-gateway         — the ingestion service
├── impl-ledger          — the accounting service
├── impl-reconcile       — the batch reconciler
├── test-harness         — property tests, fault injection
├── rollout              — migration plan, feature flags
└── comms-stakeholders   — weekly updates to execs, customer comms
```

**Parallel work happening simultaneously:**

- `research` has a scheduled `every 6h` job running a `map_reduce` loop over internal docs for relevant prior decisions. Another dreamer (`memory_gap_finder`) flags questions it notices you referencing but never answering.
- `design` has an interactive `debate` loop for contentious ADRs (three expert roles plus a judge).
- `impl-gateway` and `impl-ledger` each have a `pair_programmer` agent dispatched live by you — **running concurrently** because they're different WCs.
- `test-harness` has a `plan_execute` long plan scheduled nightly ("enumerate edge cases, propose 5 new property tests").
- `rollout` has a `hitl` loop — every proposed migration step goes through human approval.
- `comms-stakeholders` uses the business-tone inheritance path (if you set `comms-stakeholders`'s parent to `business`) — so updates sound polished, not engineer-terse.

**Bubble down:** your personal tone, professional autonomy rules, and the payments-redesign-level SLOs flow into every child. You never repeat yourself.

**Bubble up:** `memory_curator` promotes cross-project decisions ("use idempotency keys for all mutating endpoints") from `impl-gateway` to `payments-redesign`, so `impl-ledger` sees it automatically. A bigger pattern ("all our services handle timeouts via circuit-breaker + DLQ") might promote all the way to `professional`, benefiting future unrelated projects.

**What this gives you that a chat window can't:** eight concurrent threads of work, a living goal-root that accumulates the project's institutional memory, automatic propagation of decisions, and a searchable audit trail of why each call was made.

### Scenario B — Running a consulting practice

**Goal:** Operate a solo-to-small consultancy. Multiple clients, pitches, retainer work, invoicing.

**WC group:**

```
consulting            (goal-root, parent=business)
├── pipeline            — lead tracking, cold outreach, follow-ups
├── pitch-acme          — active proposal for Acme Corp
├── pitch-globex        — active proposal for Globex
├── retainer-initrode   — ongoing monthly retainer work
├── delivery-acme       — once Acme converts, active project
├── ops-invoices        — billing, timesheets, receipts
├── ops-taxes           — quarterly filings
└── marketing           — blog posts, case studies
```

**Parallel work:**

- Each `pitch-*` WC has a scheduled `summarizer` nightly that re-reads the client's stated requirements + your draft proposal and flags gaps.
- `pipeline` has a `cron="0 9 * * 1"` job that sends a weekly digest of every lead's last-contact age.
- `ops-invoices` has a `gmail`-integrated agent that drafts invoices on a schedule and awaits approval.
- `marketing` has a `reflect` loop for blog-post drafting that inherits the business-level polished tone.
- A `memory_curator` dreamer running at the `consulting` level watches for recurring client-concerns (e.g., "three clients asked about SOC 2") and promotes those to the `business` persona so future pitches preemptively address them.

**Bubble down:** personal voice + business-level polish + consulting-level commercial framing (prices in USD, payment terms, contract shape).

**Bubble up:** a client-specific lesson ("Acme prefers async communication") stays at `pitch-acme`. A pattern lesson ("small-cap fintech clients all need SOC 2 guidance") bubbles to `consulting` where it informs pipeline qualification. An even broader lesson ("all my clients prefer short proposals over long ones") bubbles to `business` where it reshapes all future client-facing work.

**What this gives you:** your consultancy starts acting like a firm with an institutional memory — which is exactly what solo consultants usually lack.

### Scenario C — Personal knowledge system

**Goal:** Build a lifelong personal knowledge base from reading, journaling, side-projects, health, relationships.

**WC group:**

```
personal           (root)
├── journal              — morning pages, reflection
├── book-notes           — what you're reading
│   ├── book-ddia        — Designing Data-Intensive Applications
│   ├── book-antifragile — Antifragile
│   └── book-meditations — Marcus Aurelius
├── side-projects
│   ├── blog             — the blog itself
│   └── homebrew-gadget  — the hardware project
├── health               — fitness, nutrition, sleep
└── relationships        — notes from conversations, birthdays, context
```

**Parallel work:**

- A `memory_curator` running at the `personal` level merges duplicated facts across book-notes ("ideas about robustness" appears in three books — can be consolidated).
- A `memory_critic` flags contradictions — maybe `book-antifragile` says X and a later blog draft assumes the opposite.
- `book-ddia` has a scheduled `reflect` loop — weekly, re-reads recent notes and asks "what's the one idea from this week?" The answer goes to memory under `book-ddia` and may promote to `book-notes`.
- `journal` has a very different tone (softer, slower) — its overlay files override the personal root. Journal output stays local to journal; it does **not** promote.
- `homebrew-gadget` might have a `plan_execute` scheduled monthly — "review my notes and propose the next build milestone."

**Bubble down:** your root voice applies universally — except where `journal/character/tone.md` softens it.

**Bubble up:** recurring ideas across books promote to `book-notes`; recurring personal patterns ("I write well in the morning, badly after 6 PM") promote to `personal` and start showing up as advice in scheduled digests.

**What this gives you:** a knowledge system where the pieces actively talk to each other, rather than a folder of markdown files you occasionally grep.

---

## 6. Skills and enrichments — the self-improvement loop

Beyond agents and loops, `sb` has two meta-mechanisms for turning observed patterns into reusable capabilities.

**Skills** are named rubrics or templates an agent can invoke — "how to write a code review", "how to structure an ADR", "how to audit a migration". Skills live in `install/default/skills/` (and `.sb/skills/`) and carry their own metrics: how often each was invoked, what its success rate looked like.

**Enrichments** are dynamic prompt context, computed at dispatch time, from one of four sources:

- `command_output` — run a shell command, inject its output.
- `file_content` — inject a file snippet (possibly globbed).
- `api_call` — hit an external API, inject the response.
- `template` — Jinja2-like rendering with in-scope variables.

Enrichments have DAG dependencies (`depends_on:` in frontmatter), so a downstream enrichment can consume an upstream one.

**The self-improvement loop:**

1. A `skill_builder` meta-agent observes your agent runs over time.
2. It notices repeated successful patterns — the same rubric applied across multiple WCs.
3. It proposes a new skill to the approval queue.
4. You review and approve.
5. Once live, the skill is available to any agent in any WC that has it in its `skills/active.md` list.

Same pipeline for `enrichment_builder` — it watches for useful context patterns ("every time you dispatched under `rehearse`, you first checked staging logs") and proposes enrichments that automate the setup.

The result: the system doesn't just *have* capabilities — it *grows* them from your work.

**Documented in:** [skill_enrichment_builders.md](skill_enrichment_builders.md).

---

## 7. Safety rails

Powerful systems need bounded behaviour. `sb` does this without being nannyish.

| Rail | What it does |
|---|---|
| **Approver plane** | Three lanes (memory / meta / human). Self-approval banned. N-of-M voting for sensitive ops. HMAC-SHA256 audit trail (`.sb/history/approver_audit.jsonl`). Time-delayed auto-approval with escalation. |
| **CODEACT sandbox** | `codeact` loop runs model-generated code, but requires `dangerous: true` declared in `agent.md`. Actual process isolation is deployer-owned — three patterns documented (firejail / unshare / containers). See [codeact_sandbox.md](codeact_sandbox.md). |
| **Budget caps** | Per-agent USD tracking with alerts. Step caps per agent (`max_steps`). Schedule job caps (`max_runs`). |
| **ACL enforcement** | Memory reads/writes gate-checked per-namespace, per-role. Tool allow-lists in `agent.md`. |
| **Sandbox enforcement at tool layer** | File-op tools respect WC-scoped path allow-lists. |
| **Rate limiting** | Token-bucket per integration route. Persistent retry queue. |
| **Error catalog** | Every failure has a typed code (`sba_err_code_t`). See [errors.md](errors.md) — 20+ documented codes. |
| **Git versioning** | All agent / skill / enrichment / prompt changes tracked in a git repo at `.sb/`. Auto-commits on approve/promote. Full history + diff + rollback via `/agents version` etc. |
| **Append-only history** | 12-aspect event store across agents, tools, LLM calls, dreams, approvals. Rotation + gzip compression. Cross-aspect joins. Canary rollback via prompt-replay harness. |
| **Hot-reload** | Picks up config and prompt changes safely without restart, but *does not* auto-execute dangerous ops. |

---

## 8. Why this stack is the right abstraction

Other tools exist in the space. Here's what this stack's shape buys you that they don't.

**Vs. a chat window.** Chat has no persistent memory, no persona hierarchy, no parallelism, no scheduler, no dreamers, no audit log. `sb` has all of them because they're not optional for work that spans weeks.

**Vs. a single-agent assistant.** Single-agent tools have one memory bucket. That means either (a) everything is mushed together and retrieval returns noise, or (b) you manage scope manually by naming conventions. The hierarchical WC system makes scope a first-class design principle, not a discipline.

**Vs. a pipeline-only workflow tool.** Pipelines are deterministic and rigid. They don't allow "think about this in the background and come back with proposals". They don't support a lab-notebook mode where you mix interactive dispatches with scheduled jobs. The WC + scheduler + dreamer mix handles both.

**Vs. a multi-agent framework without persona inheritance.** Most multi-agent frameworks coordinate by message-passing. That works for one task but doesn't compose across months of work. The persona chain is what lets agents dispatched under different WCs sound like *one coherent you*, rather than a collection of independently-calibrated assistants.

**Vs. a cloud-hosted assistant.** Your vault is files on your disk. You can back it up, commit it, grep it, move it between machines, audit it. No vendor controls your memory. No vendor can change your persona. Federation via 9P lets you share vaults when you want to, not by default.

The thesis of `sb` is that a persistent thinking system needs:

1. A scope model (WCs).
2. A persona model with inheritance (bubble down).
3. A learning model with promotion (bubble up).
4. A parallel execution model (worker pool + tool-parallel).
5. A background reasoning model (dreamers).
6. A durable memory with namespace isolation (vault).
7. An approval model (approver plane).
8. A self-improvement model (skills + enrichments).

Remove any of these and the system fails to handle real month-scale work. Include all of them and the system fits the shape of how people actually think over time.

---

## 9. Quick start

Three commands to see it work:

```bash
# 1. Start the daemon
./build/examples/sb_daemon &

# 2. In another terminal, open the client and set up three personas
./build/examples/sb_client
```

Then at the prompt:

```
/wc new personal     --title "Personal — my root"
/wc new professional --title "Day job"              --parent=personal
/wc new first-goal   --title "My first real goal"   --parent=professional
/wc use first-goal
/dispatch researcher "plan the next 3 steps on this goal"
```

```bash
# 3. See what's running, what's planned, what the brain has dreamed
/ps
/sched list
/dream list
```

---

## 10. Documentation map

A reader's guide to the rest of the docs.

**Start here if you're new:**
- [daemon/README.md](daemon/README.md) — friendly overview + tour of the user manual.
- [daemon/01-running-as-daemon.md](daemon/01-running-as-daemon.md) — turn it on, talk to it, persist across reboots.
- [daemon/02-work-context.md](daemon/02-work-context.md) — building your memory.
- [daemon/03-personal-context.md](daemon/03-personal-context.md) — personal / professional / business personas; bubble-down and bubble-up in detail.
- [daemon/04-long-running-tasks.md](daemon/04-long-running-tasks.md) — dispatches, schedules, long plans, dreamers; §4.6 parallelism math.
- [daemon/05-cheatsheet.md](daemon/05-cheatsheet.md) — every command on one page.
- [daemon/06-a-week-in-the-life.md](daemon/06-a-week-in-the-life.md) — Priya's week, all concepts in action.

**Build things:**
- [adding_agents.md](adding_agents.md) — zero-code agent authoring in 3 minutes.
- [loops.md](loops.md) — 32 loops across 11 categories; decision table at top.
- [chains.md](chains.md) — composite agents via YAML DSL.
- [codeact_sandbox.md](codeact_sandbox.md) — required reading if you enable `loop: codeact` in production.
- [skill_enrichment_builders.md](skill_enrichment_builders.md) — the self-improvement meta-agents.

**Operate and debug:**
- [dreaming_agents.md](dreaming_agents.md) — full design guide for background dreamers (1,320 lines).
- [errors.md](errors.md) — typed error codes with common fixes.

**Go deep:**
- [`sb/README.md`](../README.md) — the 12-plane architecture top-to-bottom.
- `../plan.md` — the full architectural specification.
- [`sb/include/`](../include/) — public headers define every subsystem contract.

---

## 11. Under the hood (brief)

For readers who want to know what's carrying the weight:

**12 planes.** Agent control, memory, dream, approver, working-context, skill, enrichment, history, IO router, federation, runtime, git versioning. Each plane is a cohesive subsystem with its own C source files, its own tests, its own config surface.

**Runtime primitives.** Stackful coroutines (M:N cooperative multitasking), pinned OS threads (one per core), zero-fragmentation allocator with inline 16-byte headers, cache-line alignment on all hot structs, object pools, slab allocators, worker thread pools with task stealing.

**Data structures.** O(1) hash tables (SHA-256 keyed cache), thread-safe LRU with TTL, lock-free ring buffers for streaming, HNSW vector index (100k–1M vectors, sub-ms ANN queries), token-bucket rate limiters, persistent retry queues, knowledge-graph edge stores with BFS, bloom filters for dedup.

**Models.** MiniMax M2.7 / M2.5 / M2.1 series (text, including HighSpeed variants), coding-plan-vlm / coding-plan-search (vision), image-01, video-01, music-2.6, speech-2.8-hd. Full compat layer for Anthropic, OpenAI, Gemini, Grok, GLM, Ollama.

**API infrastructure.** LRU + TTL response cache (SHA-256-keyed, thread-safe), exponential-backoff retry with circuit breaker, streaming with bounded chunk queues, auto-batching for embeddings, Prometheus metrics export.

**Everything is written in pure C11.** Zero GC overhead, deterministic memory, runs on any POSIX host.

---

## Closing

A chat window assumes you'll remember what you asked yesterday. A pipeline assumes you know every step in advance. A single-agent assistant assumes you are one person.

A second brain makes no such assumptions. It remembers for you. It decomposes large goals into groups of work contexts that run in parallel. It holds your personas distinctly and inherits them downward. It surfaces discoveries from the leaves and promotes them up. It keeps thinking while you sleep. It writes everything to disk where you can back it up, inspect it, grep it, and own it.

Big thinking, over long horizons, with many voices, on plain files. That is what this is.

**Start at [daemon/README.md](daemon/README.md). Come back to this page when you want the full picture.**
