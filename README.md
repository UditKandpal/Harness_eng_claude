# Harness Engineering Capstone — Submission

**Submitted by:** Udit Kandpal
**Date:** 2026-11-28
**Repository:** https://github.com/UditKandpal/Harness_eng_claude.git
**Submission ID:** harness-eng-capstone-20261128

This folder contains all deliverables for the Harness Engineering capstone project, with evidence of building, running, and verifying all four systems against their test suites and fixtures.

## Submission Contents

### 1. System Evidence Folders

Each system has a dedicated folder with test output and run artifacts:

#### **System 1: Claims Intake Agent** (`System_1_Claims_Intake_Agent/`)
- **Test output:** `test_output.txt` — 30 tests passed
- **Run artifacts:** Folder `20261128_040055/`
  - `summary.md` — Table of all 8 claim outcomes (4 routed, 4 escalated)
  - `traces/` — JSONL files showing turn-by-turn `stop_reason` sequence for each claim
  - `queues/` — Routed claims by queue (auto, liability, property_damage)
  - `escalations.jsonl` — Claims requiring human review
  - **Cost:** $0.1202 estimated

#### **System 2: Retail Support Context Strategy** (`System_2_Retail_Context_Strategy/`)
- **Test output:** `test_output.txt` — 28 tests passed, 2 skipped
- **Run artifacts:** Folder `20261128-040440/`
  - `budget.json` — Token accounting: 38708 baseline → 16781 assembled (56.65% reduction)
  - `context.md` — Assembled context with case facts, compressed resolved segments, active turns
  - `eval.jsonl` — 6 evaluation questions, 6/6 passed with full context
  - `eval_control.jsonl` — Case-facts-stripped variant, Q6 regressed (proves facts block value)
  - `case_facts_call.json` — LLM extraction of 12 structured fields

#### **System 3: Claude Code Configuration** (`System_3_Claude_Code_Config/`)
- **Test output:** `test_output.txt` — 35 tests passed
- **Config artifacts:** `.claude/` directory structure
  - `CLAUDE.md` — Root config (not shown here as it imports standards)
  - `standards/` — 4 shared standards files (api, database, frontend, testing)
  - `rules/` — 3 path-scoped rules (react.md, api.md, tests.md) with glob frontmatter
  - `commands/review.md` — Project-scoped `/review` command for PR analysis
  - `skills/deploy-check/SKILL.md` — Skill with `context: fork` and read-only allowed-tools
- **Validator output:** "OK" (exit code 0)

#### **System 4: Multi-Shift Quality Monitoring** (`System_4_Multi_Shift_Quality/`)
- **Test output:** `test_output.txt` — 33 tests passed
- **State artifacts:** `data/` folder
  - `hot_state.json` — 643 bytes (well under 5 KB budget)
  - `warm.sqlite` — SQLite database with indexed defects table
  - `shift_scratchpad.jsonl` — Append-only log of shift processing steps
- **Warm tier:** Seeded with 100+ defect fixtures
- **Shift output:** "Shift C: 0 new defects — 3 high + 2 medium on capacitor-bank-C-7" (from recorded response)

### 2. Reflection Brief

**File:** `reflection_brief.md`

Comprehensive evidence-grounded reflection covering:
- **Part 1 (Per-system):** 13 questions analyzing each system's key architectural decisions
  - System 1: Loop control via `stop_reason`, anti-patterns, tool design, turn counts
  - System 2: Context reduction strategy, token budgets, eval results with/without case facts
  - System 3: Path-scoped rules, forked skills, configuration hierarchy
  - System 4: SQL query optimization, crash recovery threshold, state budget
- **Part 2 (Synthesis):** 5 cross-system questions analyzing layers, determinism, context management, test coverage, blast radius
- **Part 3 (Honest assessment):** What broke during setup (httpx version conflict), what I'd change (defect-surge detection in recovery logic)

**Citation style:** Every answer cites specific artifacts (run IDs, file paths, token counts, test numbers, trace sequences) from the submission runs.

## How to Verify

### Quick Start
1. Review `reflection_brief.md` for the analysis framework
2. Cross-reference citations to the evidence folders (e.g., "run 20261128_040055" → `System_1_Claims_Intake_Agent/20261128_040055/`)
3. Spot-check key artifacts:
   - System 1: `System_1_Claims_Intake_Agent/20261128_040055/traces/claim_04_neighbor_injury.jsonl` — shows `stop_reason` sequence
   - System 2: `System_2_Retail_Context_Strategy/20261128-040440/budget.json` — shows 56.65% token reduction
   - System 3: `System_3_Claude_Code_Config/.claude/rules/react.md` — shows glob frontmatter
   - System 4: `System_4_Multi_Shift_Quality/hot_state.json` — shows 643-byte state budget

### Test Evidence
All four test suites passed on the submission date:
- System 1: 30 passed
- System 2: 28 passed, 2 skipped
- System 3: 35 passed
- System 4: 33 passed
- **Total: 126 tests in test suites**

## Environment

- **Model:** claude-haiku-4-5-20251001 (all systems)
- **Python:** 3.10.14, Linux 4.19.0-gvisor
- **Dependencies:**
  - System 1: anthropic==0.39.0, httpx<0.28
  - System 2: anthropic==0.69.0
  - System 3: Python only (no API required)
  - System 4: Ran offline with recorded response (no API spend)
- **API Spend:** ~$0.12 USD (System 1: $0.1202; System 2–4: included or offline)

## Key Insights

1. **Loop control (System 1):** The agentic loop is entirely driven by `response.stop_reason`, never by string-matching or iteration caps. This makes it robust and testable.

2. **Context management (System 2):** A 56.65% reduction in baseline token count is achieved by compressing old transcript segments while keeping active turns and case facts verbatim. The eval suite proves that removing case facts causes Q6 to regress.

3. **Configuration as code (System 3):** Path-scoped rules load selectively per file, keeping cognitive load low. Forked skills run in isolated contexts, preventing accidental state pollution or premature deployments.

4. **State budgeting (System 4):** The hot state is kept under 5 KB by storing only summaries and alerts, never raw data. The indexed SQL query filters defects by timestamp at the database layer, not in Python.

