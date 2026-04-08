# multi-agent-sdlc

A context-optimized multi-agent SDLC pipeline. Takes a Product Requirements Document (PRD) and generates a working Spring Boot codebase using a pipeline of specialized AI agents — powered by the Claude CLI.

Achieves **70–90% lower token usage** than a naive pipeline through memory compression, model tier separation, and per-file code generation.

> **Looking for the simpler reference implementation?** See [multi-agent-sdlc-basic](https://github.com/neisii/multi-agent-sdlc-basic) for the v1 pipeline (5 agents, Opus-only, no compression).

## How It Works

```
PRD
 → Compressor  (PRD → prd_summary, ~200 tokens)
 → Planner     (prd_summary → spec)
 → Compressor  (spec → spec_summary, ~300 tokens)
 → Architect   (spec_summary → architecture)
 → Compressor  (architecture → arch_summary, ~200 tokens)
 → Router      (prd_summary + arch_summary → file_plan)
 → Builder     (per-file: file_spec + arch_summary → content)   [Opus]
 → Reviewer S1 (per-file: content + requirements → PASS/FAIL)   [Sonnet]
   └─ if any FAIL:
 → Reviewer S2 (flagged files + S1 issues → VERDICT)            [Opus]
   └─ if FAIL:
 → Fixer       (issue list + flagged paths → Edit calls)        [Opus]
   └─ repeat up to max_iterations
```

| Agent | Model | Role |
|-------|-------|------|
| **Compressor** | Sonnet | Reduces full documents to ~200–300 token summaries |
| **Planner** | Sonnet | PRD summary → structured spec with REQ-N/AC-N format |
| **Architect** | Sonnet | Spec summary → system design with endpoints and entities |
| **Router** | Sonnet | Maps requirements to individual file specs |
| **Builder** | Opus | Generates one file per call (~600–800 tokens input) |
| **Reviewer S1** | Sonnet | Per-file lightweight check against requirements |
| **Reviewer S2** | Opus | Deep review of flagged files only |
| **Fixer** | Opus | Surgical edits via Read + Edit tools (no full file re-send) |

## Prerequisites

- **macOS / Linux** with Python 3.9+
- **Claude Code CLI** installed and logged in

```bash
npm install -g @anthropic-ai/claude-code
claude login
```

## Setup

```bash
git clone https://github.com/neisii/multi-agent-sdlc.git
cd multi-agent-sdlc

# No extra packages required — only stdlib + Claude CLI
pip install -r requirements.txt
```

## Usage

```bash
python3 main.py <your_prd.txt> [max_fix_iterations]
```

**Examples:**

```bash
python3 main.py example_prd.txt        # default 3 fix iterations
python3 main.py my_project.txt 5       # up to 5 fix iterations
python3 main.py my_project.txt 1       # single pass, no fix loop
```

## Output

```
v2_output/
├── prd_summary.md       # Compressed PRD (~200 tokens)
├── spec.md              # Planner output
├── spec_summary.md      # Compressed spec (~300 tokens)
├── architecture.md      # Architect output
├── arch_summary.md      # Compressed architecture (~200 tokens)
├── file_plan.json       # Router output — per-file specs
├── audit_1.md           # Reviewer report, iteration 1
├── state.json           # Full pipeline state snapshot
└── code/                # Generated Spring Boot project files
    ├── pom.xml
    └── src/...
```

## Token & Cost Report

Printed at the end of every run, with Sonnet/Opus split:

```
── Token & Cost Report ──────────────────────────────────────
Agent                  Model           In     Out
----------------------------------------------------
compressor_prd         sonnet       1,066     266
planner                sonnet         800     533
architect              sonnet         933     666
router                 sonnet         533     400
builder_file           opus         1,600   1,066
reviewer_stage1        sonnet       1,200     266
reviewer_stage2        opus         2,000     533
fixer                  opus           800     400
----------------------------------------------------
Sonnet total                        4,532   2,131
Opus total                          4,400   1,999
====================================================
TOTAL                               8,932   4,130
ALL TOKENS                         13,062

  Estimated cost: Sonnet $0.0456 + Opus $0.2599 = $0.3055
────────────────────────────────────────────────────────────
```

## Project Structure

```
multi-agent-sdlc/
├── main.py              # CLI entry point
├── orchestrator.py      # 7-step pipeline with compression loop
├── state.py             # RAW / COMPRESSED / PATCH state tiers
├── context_budget.py    # Token budgets, TokenLedger, model constants
├── requirements.txt
├── example_prd.txt      # Sample PRD (task management REST API)
└── agents/
    ├── base.py          # BaseAgent with Sonnet/Opus tier switching
    ├── compressor.py    # Memory compression layer
    ├── planner.py
    ├── architect.py
    ├── router.py        # Requirement-to-file mapper
    ├── builder.py       # Per-file Opus code generation
    ├── reviewer.py      # Two-stage review (Sonnet S1 + Opus S2)
    └── fixer.py         # Diff-based Opus fixer
```

## Design Principles

**Context isolation** — No agent ever receives the full codebase. The Compressor acts as a memory layer between pipeline stages.

**Model tier separation** — Sonnet handles all planning, routing, and lightweight review. Opus is reserved for code generation, deep review, and fixing.

**Diff-based fixing** — The Fixer prompt contains only the issue list and file paths. Claude uses the `Read` and `Edit` tools to fetch and patch files surgically — no bulk file injection.

**Per-agent token budgets** — Each agent has a hard cap (`context_budget.py`). A warning is printed if a prompt exceeds its budget before a Claude call is made.

## Limitations

- Generates Spring Boot (Java/Maven) projects only.
- Requires Claude Code CLI to be installed and authenticated.
- No support for resuming a partially completed pipeline run.
