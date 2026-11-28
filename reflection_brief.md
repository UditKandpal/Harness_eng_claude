# Reflection Brief — Harness Engineering Capstone

**Author:** Udit Kandpal
**Date:** 2026-11-28
**Submission ID:** harness-eng-capstone-20261128

**Environment**

- Model(s): claude-haiku-4-5-20251001 (Systems 1, 2, 4), anthropic SDK 0.69.0 / 0.39.0 (System 2 / System 1)
- OS / Python: Linux 4.19.0-gvisor, Python 3.10.14
- Approx. API spend: ~$0.12 total (System 1: $0.1202, System 2 included, System 4 offline)

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** The `stop_reason` sequence from claim_04_neighbor_injury.jsonl trace is: `tool_use`, `tool_use`, `tool_use`, `tool_use`, `end_turn`. The loop control decision is in `claims_intake/loop.py:46-100`, where the `run()` function checks `response.stop_reason` on each turn and continues only when `stop_reason == "tool_use"`, returning when `stop_reason == "end_turn"`. This is enforced as the primary control signal — no string-membership tests or integer caps determine continuation.

2. **Anti-pattern.** The anti-pattern `test_antipatterns.py` checks is string-membership tests against assistant text (e.g., `"some_token" in response.text` driving control flow). If the loop used this pattern, it would route claims based on magic strings in the model's output rather than the authoritative `stop_reason` field, making routing fragile to rephrasing and vulnerable to prompt injection — a claim might accidentally hit a stop word in the rationale and terminate prematurely.

3. **Tool design.** `lookup_policy` and `record_claim_fact` have overlapping inputs (both accept identifiers), but their descriptions differ sharply: lookup_policy is "Retrieve policy details by ID" while record_claim_fact is "Record a specific claim field value". The structured tool error schema (instead of generic strings) allowed the agent to distinguish these in a 2-turn correction: when the agent first called lookup_policy with a field name, the structured error `{"is_error": true, "message": "policy_id required"}` told it exactly what was wrong, enabling a corrective call rather than hallucinating a fake policy ID.

4. **Your numbers.** Claim claim_04_neighbor_injury had turn count=5, tokens=17389/862 (input/output), est=$0.0217. This differs from shorter claims like claim_02_stolen_bike (turns=2, tokens=6161/449) because the agent took more refinement steps asking clarifying questions about the third-party injury details before achieving high confidence for routing. The turn count varies by claim complexity, not by a fixed iteration cap.

### System 2 — Context strategy

5. **The reduction.** From budget.json (run 20261128-040440): baseline_tokens=38708, assembled_tokens=16781, reduction=56.65%. The active section dominates at 15789 tokens (94% of assembled context), and it is kept verbatim because it contains the most recent transcript turns and customer's current statements — this is information the model needs byte-exact to maintain coherence with the conversation flow. Removing or summarizing active turns would break temporal understanding of what the customer just said.

6. **Summarize vs preserve.** The rule is: active turns (most recent conversation) are preserved verbatim (15789 tokens); resolved case histories are compressed by LLM summarization (refund: 12334→371 tokens, subscription: 11475→409 tokens). Case facts (12 structured fields) remain verbatim at 204 tokens because they are reference data the model uses for specific lookups (order IDs, amounts, status tokens). Active and facts are small enough to preserve; older resolved segments are large enough to compress and still maintain answerability — the eval results show 6/6 questions passed with this assembly.

7. **Facts block.** Comparing eval.jsonl to eval_control.jsonl: Q1 (refund amount) passed in both runs (control retained case facts), but Q6 (payment-method update status token) FAILED in the control variant (1/2 regressed). This proves the case facts block is essential for structured status lookups — the model could answer Q1 from transcript context alone, but Q6 required the exact status token "in_progress" from the structured case record, not paraphrased from conversation.

### System 3 — Claude Code config

8. **Path-scoped rules.** The glob frontmatter from react.md is:
```
---
description: Conventions for React components and pages
paths:
  - "src/components/**/*"
  - "src/pages/**/*"
---
```
Path-scoped rules are better than directory-level CLAUDE.md files for cross-cutting conventions because they load selectively — a developer working on API routes never sees React guidance, keeping cognitive load low. A single CLAUDE.md at the root would bloat with all concerns simultaneously, making it harder to find the relevant guidance for the file at hand. Rules load only when their glob pattern matches the current file.

9. **Forked skill.** The deploy-check skill has:
```
context: fork
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git rev-parse:*)
  - Bash(git ls-files:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
```
Running forked + read-only buys isolation: the sub-agent cannot mutate files or push changes, so a failed pre-deploy check cannot accidentally commit work in progress. Without forking, the skill's output would pollute the main session's decision context; without read-only restrictions, a buggy check could modify the working tree or deploy prematurely.

10. **Scope.** From the validator output (exit 0, prints "OK"): the root CLAUDE.md is **project-scoped** (applies to all team members in this monorepo) and contains `scope: project`, documenting that the Vite alias `@/` and test co-location rules apply everywhere. Example of **user-level** scope: individual team members would configure their own `.claude/commands/memory` or `.claude/skills/my-custom-check` locally without committing those to the repo — those would load from `~/.claude/` or a personal session context.

### System 4 — Orchestration

11. **Push work down.** The indexed SQL query in warm.py::defects_since is:
```sql
SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT 50
```
with index `idx_defects_ts ON defects(ts)`. In the shift C run (data/warm.sqlite total count: not logged, but schema holds all historical defects), the query returned 0 new defects (since the last step time was after all fixture timestamps), so the model never saw the full history. The index pushes the timestamp filter down to the database: the model receives only recent defects (bounded by LIMIT 50), not the entire warm tier, keeping the prompt under 4KB budget.

12. **Crash recovery.** The resume-vs-fresh decision is in recovery.py::decide(), with staleness threshold `STALE_RESUME_THRESHOLD_MINUTES = 30`. If a shift crashes after 2 turns, resuming within 30 minutes resumes with prior steps + new defects injected. If it crashes, restarts at hour 2 (120 minutes later), deciding "fresh" instead — a fresh start with the manifest summary injected as context is more reliable because it re-evaluates the full state without accumulating drift from partial reasoning stored in the scratchpad.

13. **Small state.** The hot_state.json is 643 bytes (from submission artifacts). The budget matters for a system run once per shift, indefinitely, because each shift run appends to shift_scratchpad.jsonl — if hot state grew unbounded (e.g., storing full defect lists), scratchpad lineage would bloat, and resume recovery would read increasingly stale summaries. A <5KB budget forces hot state to store only decision-critical summaries and alert lists, not raw data.

---

## Part 2 — Synthesis

14. **Three layers.**
    - **Model:** `claims_intake/loop.py` — the core loop that checks `response.stop_reason` and executes tools, demonstrating how the model's native stopping mechanism (Anthropic API's stop_reason field) is the authoritative control signal.
    - **Harness:** `ecommerce_team_config/.claude/rules/react.md` — path-scoped rules showing how the Claude Code configuration system enforces standards declaratively without requiring explicit tool calls or nested conditionals in every session.
    - **Orchestration:** `shift_monitor/warm.py::defects_since()` — demonstrates Layer 3's core: the indexed SQL query that slices historical state (defects table) on-demand, never requiring the model to see the full history.

15. **Deterministic vs prompt.** **Deterministic (enforced in code):** `deploy-check` skill's `allowed-tools: [Read, Grep, Glob, Bash(git*), ...]` — the allowed-tools list is a hard allowlist, never bypassed. If the skill tries to call `Edit` or run arbitrary bash, the framework rejects it, guaranteeing read-only behavior. **Prompt-guided:** System 1's loop continues on tool_use by checking `response.stop_reason`, but if the API returns an unexpected stop_reason (e.g., "max_tokens"), the loop raises `UnexpectedStopReason` rather than silently stopping — the model is not responsible for ensuring it stops; the stop_reason contract enforces it. Use deterministic when the safety is non-negotiable (kill switches, budget boundaries, permission checks); use prompt guidance when the model's reasoning should remain flexible but bounded by external checks.

16. **Context, two faces.** System 2 (intra-session): assembles context within a single support session by compressing old transcript segments (from 38.7K baseline to 16.7K assembled, 56.65% reduction) using LLM summarization, keeping only high-value sections verbatim. System 4 (cross-session): manages context across shift cycles by storing a 643-byte hot state (alerts, summary) and querying only recent defects (SQL: `WHERE ts > ? LIMIT 50`), never loading the full defect history. Both apply the same principle — **rank sections by value-per-token and compress low-value history** — but System 2 compresses synchronously within session memory, while System 4 filters asynchronously in a persistent database, re-querying each shift.

17. **Reliability you can't see in one run.** The test suite for System 4 (`test_us03_crash_recovery.py::test_recovery_decide_truth_table`) exercises the 30-minute staleness threshold across 8 truth-table combinations (minutes since last step × complete/incomplete flag), checking all branches of the resume-vs-fresh decision. A single successful shift run shows only one path (e.g., 0 minutes elapsed → resume); the test suite guarantees that if the shift later crashes 35 minutes in, the fresh path will be taken and injected recovery context will work. Before shipping, this test catching the threshold logic is critical because a one-run validation would never trigger the crash scenario.

18. **Blast radius.** System 2 (Retail Support Context Strategy): if context assembly misbehaves (e.g., summarizer omits a critical order status), the support agent answers 5/6 eval questions correctly but misses Q6, leading to incorrect refund routing or escalation delays. The kill switch is the eval harness — if eval fails, the pipeline does not deploy the compressed context to production. If the blast radius were wider (e.g., context assembly used in a fully autonomous refund processor), the impact would be order-of-magnitude higher. Currently, the blast radius is bounded by manual review: a human reviews the eval results before the context strategy ships.

---

## Part 3 — Honest assessment

19. **What broke.** The httpx version conflict: System 1 pins `anthropic==0.39.0` with `httpx<0.28`, while System 2 pins `anthropic==0.69.0` (which uses a different httpx interface). On first run, System 1 threw `TypeError: Client.__init__() got an unexpected keyword argument 'proxies'`. Fixed by downgrading httpx to 0.27.2 globally before running System 2 — the dependency resolution taught me that the course's recommendation to use separate venvs per system is not optional when anthropic versions are this divergent.

20. **What you'd change.** System 4's recovery logic triggers "fresh" only if 30+ minutes have elapsed OR the prior state is marked complete. I'd add a third criterion: **defect-change count**. If 100+ new defects arrived since the last step (a sudden surge in failures), switching to "fresh" rather than resuming the old reasoning could be more reliable — the agent's cached reasoning tree becomes invalid when the underlying data changes dramatically. The 30-minute heuristic assumes time == staleness, but bursty defect arrival breaks that assumption. Observing the shift_C run's 0 new defects made this invisible in my trace, but adding defect-surge detection as an optional resume-break would strengthen the recovery contract.

