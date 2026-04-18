# Second Brain (`sb`) — A Living Agent Framework

> **One harness. Many minds. Zero code to add a new one.**

Second Brain is a C-based runtime for long-running, memory-aware AI agents. It is not a single agent—it is the **harness** that hosts dozens of specialized agents, each with its own focus area, sandbox, and evolving memory. Agents are **zero-code**: drop a folder into `install/default/agents/<id>/` and it is live on the next launch (or immediately, via file-watcher hot-reload).

---

## Table of Contents

1. [The Harness Architecture](#the-harness-architecture)
2. [Agents: Zero-Code, Self-Evolving, Reviewable](#agents-zero-code-self-evolving-reviewable)
3. [Memory: How It Grows and How It Guides](#memory-how-it-grows-and-how-it-guides)
4. [Work Contexts: Focus + Character + Sandbox](#work-contexts-focus--character--sandbox)
5. [The Rest of the Brain](#the-rest-of-the-brain)
   - [32 Loop Kinds](#32-loop-kinds)
   - [Hierarchical Orchestration](#hierarchical-orchestration)
   - [Scheduler & Concurrency](#scheduler--concurrency)
   - [History & Observability](#history--observability)
   - [Skills, Enrichments & Plugins](#skills-enrichments--plugins)
   - [Security: Sandboxing](#security-sandboxing)
   - [Multi-Model Support](#multi-model-support)
6. [Quick Start](#quick-start)
7. [Documentation](#documentation)

---

## The Harness Architecture

Second Brain separates **what runs** (the harness) from **what thinks** (the agents).

```
┌─────────────────────────────────────────────────────────────┐
│                     SECOND BRAIN HARNESS                     │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐ │
│  │ Scheduler│  │  Vault  │  │ History │  │  Agent Registry │ │
│  │(coroutine│  │(markdown│  │(event   │  │  (hot-reload)   │ │
│  │  pools)  │  │  nodes) │  │  log)   │  │                 │ │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────────┬────────┘ │
│       └─────────────┴─────────────┴────────────────┘          │
│                         │                                    │
│              ┌──────────┴──────────┐                         │
│              │   Work Context (WC)  │  ← per-task focus area │
│              │  + focus manifest    │                         │
│              │  + character files   │                         │
│              │  + sandbox rules     │                         │
│              └──────────┬──────────┘                         │
│                         │                                    │
│              ┌──────────┴──────────┐                         │
│              │    AGENT INSTANCE    │  ← one of 32+ loops    │
│              │   (react / plan_exec │     or a composite     │
│              │    / orchestrate /   │     chain pipeline)    │
│              │     debate / ... )   │                         │
│              └─────────────────────┘                         │
└─────────────────────────────────────────────────────────────┘
```

The harness provides:

- **Lifecycle**: context creation, agent lookup, tool dispatch, run tracking
- **Persistence**: a markdown-based vault, semantic recall via HNSW vectors, and session transcripts
- **Observation**: structured event history (runs, tool calls, memory ops, errors, chat)
- **Concurrency**: coroutine-lite scheduler with separate worker and I/O pools
- **Isolation**: per-work-context sandbox rules and per-agent tool allow-lists

Agents bring:

- **Personality**: system prompt + character files + focus manifest
- **Capability**: tool bindings (web search, file I/O, shell, browser, vault query, ...)
- **Strategy**: one of 32 loop kinds, or a composite chain of multiple loops
- **Memory policy**: local vs. shared vs. global read/write, auto-tagging

---

## Agents: Zero-Code, Self-Evolving, Reviewable

### Zero-Code Agent Addition

An agent is a folder. The minimum is three files:

```
install/default/agents/my_agent/
├── agent.md          # frontmatter: loop kind, model, memory policy, tools
├── system_prompt.md  # the agent's identity and instructions
└── control_fragment.md  # (optional) extra context for the control plane
```

Drop it in. The file watcher picks it up. No C to compile. No YAML to edit. The control plane's `/dispatch` command can now route tasks to it.

### Self-Evolving Agents

Some agents are **meta-agents**—they exist to improve other agents:

| Meta-Agent | Purpose |
|---|---|
| `memory_prompt_reviewer` | Reads a memory-subsystem prompt and produces a critique |
| `memory_prompt_tuner` | Takes the critique and writes an improved `.proposed.md` |
| `memory_critic` | Evaluates whether a memory node is well-formed and well-tagged |
| `memory_curator` | Compacts, deduplicates, and elevates high-value nodes |
| `memory_gap_finder` | Scans work contexts for missing memory and proposes additions |
| `memory_architect` | Redesigns tag taxonomies and vault structure |
| `agent_prompt_architect` | Redesigns an agent's system prompt based on observed failures |
| `agent_prompt_reviewer` | Reviews prompt changes for safety and consistency |

These agents operate on the **same memory surface** as production agents. They read from the vault, write proposals to draft nodes, and leave review trails in history. A human (or another agent) approves before promotion.

### Review & Approval Flow

```
Production agent runs → history captures errors/gaps
         ↓
Meta-agent (reviewer) reads history + vault → writes critique node
         ↓
Meta-agent (tuner) reads critique → writes proposed improvement
         ↓
Human or escalation agent approves → promoted to live agent config
         ↓
Hot-reload applies change without restart
```

This is **self-evolution with guardrails**: the system can propose its own improvements, but nothing changes without review.

### 49+ Stock Agents

The framework ships with 49+ production agents covering:

- **Coding**: `minimal_coder`, `polyglot_coder`, `sandbox_coder`, `pair_programmer`, `refactorer`, `tester`
- **Analysis**: `analyzer`, `auditor`, `explorer`, `repo_investigator`, `triangulator`
- **Writing**: `writer`, `editor_agent`, `summarizer`, `hub_composer`
- **Planning**: `planner`, `plan_act`, `schedule_planner`, `recipe_runner`
- **Memory**: `memory_grounded`, `auto_tagger`, `memory_compactor`, `memory_critic`, `memory_curator`
- **Meta**: `agent_author`, `agent_prompt_architect`, `chain_designer`, `mode_router`
- **Integration**: `weather_fetcher`, `web_researcher`, `nl_shell`, `interactive_helper`
- **Orchestration**: `triage_pipeline`, `debater`, `escalator`, `executor`

---

## Memory: How It Grows and How It Guides

Second Brain uses a **three-tier memory model**. Memory is not a cache—it is a **growing, curated body of knowledge** that shapes how agents behave.

### Tier 1: The Vault (Persistent Document Store)

The vault is a folder of markdown nodes under `.sb/vault/nodes/`. Each node has YAML frontmatter:

```yaml
---
id: abc123
tags: [session, researcher, 2026-04]
created: 2026-04-18T10:00:00Z
---
# Content here
```

Agents read and write nodes via `mem_query_tag`, `mem_read_node`, `mem_write_node`. The vault is:

- **Durable**: survives process restarts
- **Tag-addressable**: query by tag, not by path
- **Versioned**: nodes can be updated, history tracks mutations
- **Exportable**: 9P server exposes vault as a filesystem for external tools

### Tier 2: Semantic Recall (Vector Search)

When the vault grows large, tag queries are not enough. The framework maintains an **HNSW approximate-nearest-neighbor index** over embedding vectors:

1. Every node with a `vector` file (`.sb/vault/vectors/<id>.f32`) is indexed
2. New nodes are embedded via the LLM provider's embedding API
3. `mem_recall_semantic` searches by vector similarity, not keyword
4. The index is snapshotted to `.sb/vault/hnsw.bin` for fast restart

This lets an agent ask: *"What do I know about this?"* and get back the most relevant past work—even if the tags don't match.

### Tier 3: Work-Context Memory (Ephemeral + Focused)

Each task runs inside a **work context** (`sba_wc_t`). The context carries:

- **Focus files**: project-specific documents injected into the agent's prompt
- **Character files**: per-agent personality overrides for this context
- **Local memory**: a slice of the vault scoped to this context's tags
- **Session state**: the current conversation, tool outputs, chain stage outputs

Focus files are the bridge between long-term vault memory and immediate task context. They are **populated by the user or by meta-agents** and tell the agent: *"Here is what matters for this specific problem."*

### How Memory Evolves Over Time

```
Day 1: Agent writes a session node to the vault
        ↓
Day 2: Auto-tagger suggests better tags; curator approves
        ↓
Day 3: Memory gap finder notices related work in another context
        ↓
Day 4: Semantic index rebuilt; node now discoverable via similarity
        ↓
Day 5: Compactor merges 3 small nodes into 1 comprehensive note
        ↓
Day 6: Agent working on similar task → semantic recall surfaces
        the compacted node → agent's prompt enriched with prior art
        ↓
Day 7: Agent produces better output because it remembers
```

### Memory Influences Workflow

When an agent receives a task, the harness assembles its prompt in this order:

1. **Base system prompt** (from `system_prompt.md`)
2. **Character manifest** (from work context `character/` files)
3. **Focus manifest** (from work context `focus/` files)
4. **Memory injection** (vault nodes tagged for this agent/context)
5. **User task** (the actual request)

The agent's **memory policy** (declared in `agent.md` frontmatter) controls which tiers are consulted:

```yaml
memory:
  local: true        # query work-context-local vault slice
  shared: true       # query cross-context shared nodes
  global_read: true  # read from global vault
  global_write: false # only meta-agents write globally
  auto_tag: true     # after session, auto-tagger reviews node
```

An agent with `memory.local: true` but `memory.shared: false` is **focused**: it sees only its own context's history. An agent with `global_read: true` is **omniscient within the vault**: it can draw on everything the brain has ever learned.

---

## Work Contexts: Focus + Character + Sandbox

A **work context** is a named problem domain with its own files, rules, and memory scope.

```
.sb/work_contexts/my_project/
├── focus/
│   ├── architecture.md      # injected into agent prompt
│   ├── api_contracts.md
│   └── style_guide.md
├── character/
│   ├── minimal_coder.md     # "be terse, no comments"
│   └── writer.md            # "AP style, active voice"
└── sandbox.md               # allow/deny rules for file ops
```

### Focus Files

Focus files are **project-specific knowledge** that follows the task. When you dispatch to `minimal_coder` inside `my_project`, the harness injects `focus/architecture.md` and `focus/api_contracts.md` into the prompt. The agent does not need to ask *"what codebase is this?"*—it already knows.

### Character Files

Character files **override an agent's personality for a specific context**. The same `writer` agent can be:

- Formal in `work_contexts/legal/character/writer.md`
- Casual in `work_contexts/blog/character/writer.md`
- Technical in `work_contexts/docs/character/writer.md`

### Sandbox Rules

Each context can declare a `sandbox.md`:

```yaml
allow_read:
  - "src/**/*.c"
  - "docs/**/*.md"
deny_write:
  - "*.key"
  - "*.pem"
allow_exec:
  - "make test"
  - "python -m pytest"
```

All file-write, read, and shell-exec tool calls are checked against the sandbox at runtime. A denied operation returns an error to the agent, which can adapt its strategy.

---

## The Rest of the Brain

### 32 Loop Kinds

The framework ships 32 loop strategies, from simple to composite:

| Category | Loops | Use Case |
|---|---|---|
| **Single-shot** | `single`, `single_tool` | One LLM call, maybe one tool |
| **Iterative** | `react`, `plan_execute`, `tool_first`, `tool_chain` | Think → act → observe → repeat |
| **Reflective** | `reflect`, `critique_revise` | Draft → critique → improve |
| **Parallel** | `tool_parallel`, `map_reduce`, `tree_of_thought` | Fan out, collect, reduce |
| **Interactive** | `chat`, `confirm`, `interactive` | Human-in-the-loop |
| **Debate** | `debate`, `adversarial` | Multiple agents argue, judge decides |
| **Service** | `web_service`, `webhook`, `daemon` | Always-on endpoints |
| **Code** | `codeact` | Model writes and runs code (sandboxed) |
| **Composite** | `chain` | YAML-authored multi-stage pipeline |
| **Orchestration** | `orchestrate` | Hierarchical multi-agent delegation |

The `chain` loop composes other loops into pipelines:

```yaml
chain:
  - stage: classify
    loop: single
    agent: classifier
  - stage: parallel_work
    parallel:
      - loop: react
        agent: researcher
      - loop: react
        agent: coder
  - stage: synthesize
    loop: single
    agent: writer
    output_final: true
```

### Hierarchical Orchestration

The `orchestrate` loop enables **true multi-agent delegation**. An orchestrator agent:

1. Receives a complex task
2. Uses `spawn_child` to dispatch sub-tasks to specialist agents
3. Uses `list_children` to monitor progress
4. Synthesizes results into a coherent final output

Child agents run in their own coroutines with their own memory policies, tools, and sandboxes. The orchestrator sees their outputs via the shared history stream.

### Scheduler & Concurrency

The scheduler (`sb_scheduler.h`) provides:

- **Worker pool**: CPU-bound tasks (parsing, reasoning)
- **I/O pool**: HTTP-bound tasks (LLM calls, web search, file I/O)
- **Fire-and-forget**: `sb_spawn_io` for background agent runs
- **Await primitives**: `sb_await`, `sb_await_all`, `sb_await_any`
- **Cancellation**: cooperative task cancellation

Agents run as coroutines, not threads. The scheduler multiplexes hundreds of concurrent agents onto a small pool of native threads.

### History & Observability

Every significant event is logged to `.sb/history/` as one JSONL file per aspect:

| Aspect | Events |
|---|---|
| `runs` | Agent start, end, status (ok / degraded / err) |
| `tool_calls` | Name, arguments, result, latency, success/failure |
| `memory_ops` | Vault reads, writes, tag queries |
| `errors` | Structured error taxonomy with recovery hints |
| `chat_transcript` | Full LLM conversation (opt-in, high volume) |
| `prompt_renders` | Final assembled prompt sent to LLM (opt-in) |
| `cli_commands` | User `/` commands |

Aspects can be toggled at runtime via `/hist on <aspect>` / `/hist off <aspect>`. The log is append-only, rotated, and purgeable by retention policy.

### Skills, Enrichments & Plugins

**Skills** are reusable tool bundles. An agent declares `skills: [web, vault]` in its frontmatter and gains all tools in those bundles.

**Enrichments** are prompt transformers that run before the LLM call:

- `vault_query`: inject relevant vault nodes into the prompt
- `wc_slice`: inject focus/character manifests
- `history_window`: inject recent run history
- `agent_status`: inject current load and queue depth

**Plugins** bridge to external systems:

- **Browser**: CDP-based tab control, page navigation, DOM extraction
- **I/O Router**: Telegram, Slack, WhatsApp, WebSocket inbound events
- **Export**: Convert sb agents to Claude Code, Cursor, OpenCode, Continue formats
- **MCP**: Model Context Protocol server (stdio transport, HTTP/SSE reserved for v2)

### Security: Sandboxing

Three layers of isolation:

1. **Tool sandbox**: `sandbox.md` allow/deny lists for file ops and shell exec
2. **CodeAct sandbox**: Model-generated code runs in a restricted subprocess (no network, no write outside cwd, timeout)
3. **Vault isolation**: Agents only see nodes their memory policy permits

The `tool_sandbox` field in `agent.md` selects a preset: `cwd` (default, project-relative), `none` (unrestricted, dangerous), or a custom path.

### Multi-Model Support

The harness abstracts over LLM providers via a unified `llm_provider_t` interface:

| Provider | Status |
|---|---|
| OpenAI | ✅ Full (GPT-4, GPT-4o, o1, embeddings) |
| Anthropic | ✅ Full (Claude 3/3.5/3.7, embeddings) |
| Gemini | ✅ Full (1.5 Pro/Flash, embeddings) |
| Grok | ✅ Full |
| GLM (Zhipu) | ✅ Full |
| Ollama | ✅ Full (local models) |
| Minimax | ✅ Full (M2, embeddings) |

Each provider implements: chat completion (sync + stream), embeddings, and error translation. Agents declare their preferred model in `agent.md`; the control plane can override at dispatch time.

---

## Quick Start

```bash
# Build
mkdir build && cd build
cmake .. -DSBA_WITH_0P=OFF -DSBA_WITH_LIBFYAML=OFF
make -j$(nproc)

# Run tests
ctest --output-on-failure

# Launch REPL
./sb

# Inside the REPL
sb> /agents                    # list all loaded agents
sb> /agents researcher         # detail view
sb> /run researcher "Find papers on HNSW indexing"  # direct dispatch
sb> /dispatch "Write a Python script to fetch weather"  # control plane picks
sb> /reload-agents             # rescan agent folders
sb> /quit
```

### Add Your First Agent (3 Minutes)

```bash
mkdir -p install/default/agents/my_helper
cat > install/default/agents/my_helper/agent.md << 'EOF'
---
id: my_helper
name: My Helper
loop: react
model: gpt-4o
memory:
  local: true
  shared: true
tools:
  - web_search
  - read_file
  - write_file
---
EOF

cat > install/default/agents/my_helper/system_prompt.md << 'EOF'
You are My Helper, a concise research assistant.
When asked a question, search the web, read relevant pages,
and write a summary to the vault with proper tags.
EOF

# Done. The file watcher will pick it up, or run /reload-agents.
```

---

## Documentation

```
docs/
├── README.md              ← you are here
├── adding_agents.md       ← create your first agent in 3 minutes
├── loops.md               ← reference: all 32 loop kinds + decision table
├── chains.md              ← composite agents: YAML-authored pipelines
└── codeact_sandbox.md     ← deployer guide: isolating model-generated code
```

The full architecture specification, roadmap, and gap-closure plan live in [`plan.md`](plan.md). Key sections:

- **§4-§5** — folder layout and `agent.md` frontmatter schema
- **§6** — full loop catalogue with complexity notes
- **§10** — two-tier memory design (vault + semantic)
- **§11** — hot reload mechanism
- **§24** — composite agents (the `chain` loop)
- **§27** — gap-closure plan (5 waves, tracked gaps)
- **§29** — work contexts: focus, character, sandbox
- **§33** — history aspect system
- **§34** — plugins, skills, enrichments, and export formats

---


