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

3. **Tool design.** The tools `classify_claim` and `assess_severity` have overlapping semantic scope (both care about claim characteristics), but their descriptions and inputs are distinct: classify_claim takes (claim_type, confidence, rationale) while assess_severity takes (severity, rationale). This separation prevents misrouting — in claim_04_neighbor_injury.jsonl trace turn 3, the agent calls both in sequence, using classify_claim to determine claim type and assess_severity to evaluate the injury severity independently. The structured input schema for each tool (not freeform text) lets Claude know exactly which fields are expected; mismatched inputs would surface as validation errors that guide correction rather than silent misinterpretation.

4. **Your numbers.** Claim claim_03_water_damage had turn count=5, clarifications_asked=1, tokens=16746/856, est=$0.021. This contrasts with shorter claims like claim_02_stolen_bike (turns=2, clarifications=0, $0.0084): claim_03 called request_clarification in turn 3 asking "What caused the water to enter your basement — was it from your home's plumbing system, heavy rain/external water intrusion, or another source?" This clarification added turns to disambiguate between property_damage and liability routing. The 5-turn cost reflects that clarifying questions drive additional model reasoning, not a fixed iteration cap.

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
Path-scoped rules are better than directory-level CLAUDE.md files (placed in `src/components/CLAUDE.md` and `src/pages/CLAUDE.md`) for cross-cutting conventions because: (1) A single rule file covers both directories with one glob pattern, rather than duplicating conventions in two separate CLAUDE.md files. (2) When a developer edits `src/components/Button.tsx`, the rules load based on the glob `src/components/**/*`, but the developer doesn't need separate CLAUDE.md context files scattered through the tree. (3) As shown in root CLAUDE.md's scope table, directory-level CLAUDE.md files are narrower in scope; the config prefers `.claude/rules/` with glob `paths:` for conventions that span the codebase, keeping the architecture cleaner.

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

10. **Scope.** From CLAUDE.md's scope table: **Project-level** (`./CLAUDE.md`, `.claude/standards/`, `.claude/rules/`) applies to "this repo. Lives in git. Shared with the whole team." **User-level** (`~/.claude/CLAUDE.md`, `~/.claude/commands/`) is "Personal preferences. **Not shared via version control** — they stay on your laptop and never reach teammates." Example: a team member adds their personal `/morning-standup` skill to `~/.claude/skills/morning-standup/SKILL.md`; this loads only for them, never shared. Meanwhile, the project-level `/review` and `/deploy-check` commands (in `.claude/commands/` and `.claude/skills/` under git) load for all team members. The validator output confirms: "OK" (exit 0, submitted in System_3_Claude_Code_Config/validator_output.txt).

### System 4 — Orchestration

11. **Push work down.** The indexed SQL query in warm.py::defects_since is:
```sql
SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT 50
```
with index `idx_defects_ts ON defects(ts)`. When shift C ran with `--since 2026-04-01T00:00:00Z`, the query returned 17 new defects (spanning from 2026-04-01 to 2026-04-29) rather than querying the full 40 defects in warm.sqlite. The index pushes the timestamp filter down to the database layer: the model received a SQL-filtered slice (17 defects, ~1.5 KB) instead of full history. The index on `ts` makes this filter efficient without table scan. LIMIT 50 provides the safety bound — the model never sees more than 50 defects per invocation, keeping the prompt under 4KB budget.

12. **Crash recovery.** The resume-vs-fresh decision is in recovery.py::decide(), with staleness threshold `STALE_RESUME_THRESHOLD_MINUTES = 30`. If a shift crashes after 2 turns, resuming within 30 minutes resumes with prior steps + new defects injected. If it crashes, restarts at hour 2 (120 minutes later), deciding "fresh" instead — a fresh start with the manifest summary injected as context is more reliable because it re-evaluates the full state without accumulating drift from partial reasoning stored in the scratchpad.

13. **Small state.** The filtered shift run (--since 2026-04-01T00:00:00Z) produced hot_state.json at 965 bytes (still under 5 KB budget). The budget matters for indefinite operation because: (1) each shift appends to shift_scratchpad.jsonl, building a lineage of findings; (2) forked investigations copy the hot_state to isolated fork directories using `fork_for_hypothesis()` in fork.py, then merge findings back via `merge_findings()` by appending to the main scratchpad; (3) if hot state stored full defect lists (not summaries), each fork would bloat, scratchpad merge would accumulate redundancy, and resume recovery would read stale compound findings. A <5 KB state budget forces storage of only decision-critical summaries (alert strings, threshold statuses) and recent_defect_hashes (a list of IDs, not full objects), not raw data.

---

## Part 2 — Synthesis

14. **Three layers.**
    - **Model:** `claims_intake/loop.py` — the core loop that checks `response.stop_reason` and executes tools, demonstrating how the model's native stopping mechanism (Anthropic API's stop_reason field) is the authoritative control signal.
    - **Harness:** `ecommerce_team_config/.claude/rules/react.md` — path-scoped rules showing how the Claude Code configuration system enforces standards declaratively without requiring explicit tool calls or nested conditionals in every session.
    - **Orchestration:** `shift_monitor/warm.py::defects_since()` — demonstrates Layer 3's core: the indexed SQL query that slices historical state (defects table) on-demand, never requiring the model to see the full history.

15. **Deterministic vs prompt.** **Deterministic (enforced in code):** `deploy-check` skill's `allowed-tools: [Read, Grep, Glob, Bash(git*), ...]` — the allowed-tools list is a hard allowlist, never bypassed. If the skill tries to call `Edit` or run arbitrary bash, the framework rejects it, guaranteeing read-only behavior. **Prompt-guided:** System 3's `/review` command (in `.claude/commands/review.md`) guides reviewers through an interview pattern: "Before reporting any findings, ask clarifying questions when intent is ambiguous. Trigger the interview pattern when: (1) The diff adds or removes a dependency... (2) The diff changes a public API response shape..." This guidance depends on the reviewer reading and internalizing the instructions, not code enforcement. Use deterministic when safety is non-negotiable (permissions, budgets, kill switches); use prompt guidance when reasoning should remain flexible but bounded by external checks (reviewer judgment, clarification patterns).

16. **Context, two faces.** System 2 (intra-session): assembles context within a single support session by compressing old transcript segments (from 38.7K baseline to 16.7K assembled, 56.65% reduction) using LLM summarization, keeping only high-value sections verbatim. System 4 (cross-session): manages context across shift cycles by storing a 643-byte hot state (alerts, summary) and querying only recent defects (SQL: `WHERE ts > ? LIMIT 50`), never loading the full defect history. Both apply the same principle — **rank sections by value-per-token and compress low-value history** — but System 2 compresses synchronously within session memory, while System 4 filters asynchronously in a persistent database, re-querying each shift.

17. **Reliability you can't see in one run.** The test suite for System 4 (`test_us03_crash_recovery.py::test_recovery_decide_truth_table`) exercises the 30-minute staleness threshold across 8 truth-table combinations (minutes since last step × complete/incomplete flag), checking all branches of the resume-vs-fresh decision. A single successful shift run shows only one path (e.g., 0 minutes elapsed → resume); the test suite guarantees that if the shift later crashes 35 minutes in, the fresh path will be taken and injected recovery context will work. Before shipping, this test catching the threshold logic is critical because a one-run validation would never trigger the crash scenario.

18. **Blast radius.** System 2 (Retail Support Context Strategy): if context assembly misbehaves (e.g., summarizer omits a critical order status), the support agent answers 5/6 eval questions correctly but misses Q6, leading to incorrect refund routing or escalation delays. The kill switch is the eval harness — if eval fails, the pipeline does not deploy the compressed context to production. If the blast radius were wider (e.g., context assembly used in a fully autonomous refund processor), the impact would be order-of-magnitude higher. Currently, the blast radius is bounded by manual review: a human reviews the eval results before the context strategy ships.

---

## Part 3 — Honest assessment

19. **What broke.** System 1's first run failed with `TypeError: Client.__init__() got an unexpected keyword argument 'proxies'` when trying to initialize the Anthropic client. Root cause: System 1 pins `anthropic==0.39.0` with `httpx<0.28`, but after initially installing anthropic==0.69.0 (for System 2), httpx had upgraded to a version incompatible with 0.39.0's proxy-handling code. Fix: downgraded to `pip install 'httpx<0.28'` before System 1's run, forcing the older httpx version. This taught me that the course's recommendation to use separate venvs per system is not optional when anthropic versions diverge this far — the pyproject.toml pins are version-specific and global pip installs conflict.

20. **What you'd change.** System 4's recovery logic triggers "fresh" only if 30+ minutes have elapsed OR the prior state is marked complete. I'd add a third criterion: **defect-change count**. If 100+ new defects arrived since the last step (a sudden surge in failures), switching to "fresh" rather than resuming the old reasoning could be more reliable — the agent's cached reasoning tree becomes invalid when the underlying data changes dramatically. The 30-minute heuristic assumes time == staleness, but bursty defect arrival breaks that assumption. Observing the shift_C run's 0 new defects made this invisible in my trace, but adding defect-surge detection as an optional resume-break would strengthen the recovery contract.

