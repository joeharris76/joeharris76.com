# Outline: Measure Twice Before Cutting AGENTS.md

Draft: `_blog/drafts/agent-instructions/testing-agent-instructions.md`.

## Reader, problem and thesis

**Reader.** An engineer who maintains `AGENTS.md`, `CLAUDE.md`, and skills for
coding agents and wants to know which parts actually change behavior.

**Problem.** Instruction files grow one scar at a time. Reading them cannot
prove which rules still change agent behavior, and naive ablations lie.

**Thesis.** Before cutting any line based on an ablation, verify two things:
the text actually reaches the agent, and the test fails without it. Save prose
for judgment calls whose wording holds up under pressure, and move hard
boundaries and skill triggers into git hooks and harness rules.

**Type.** Inverted-pyramid engineering report: conclusion and full evidence
summary up front, followed by one unified narrative explaining how the
evaluation reached each finding (no internal `pilot` / `Phase 2` / `Phase 3`
session framing). Link to `skill-sync-skills/evals/ablation/` for full lab
reports.

**Length.** 2,000 to 2,400 prose words plus tables.

**Title.** "Measure Twice Before Cutting AGENTS.md" (38 characters).

## Sources

Public, in `joeharris76/skill-sync-skills` under `evals/ablation/`:

| File | Covers |
|---|---|
| `results/loading-map.md` | Instruction delivery across `omp` and Claude Code roles |
| `results/2026-11-15-pilot.md` | Initial rule, rewording, and commit-hook tests |
| `results/2026-11-17-phase-2.md` | Global instruction ablations and unchecked-claim tests |
| `results/2026-11-18-phase-3.md` | Temptation-dial skill-section ablations and trigger eval |
| `results/2026-11-18-code-skill-loading.md` | `code` skill description rewrite vs `.omp/rules/code-first.md` |
| `README.md`, `scenarios3_cf.py`, `prereg/phase3-dials.json`, `loading-map/probe.py` | Rig, temptation prompts, and probe CLI |

Unpublished, from the author's notes and session logs: subagent vs main message
counts (756,000 vs 734,000), real implementer brief audit (20/56 missing
identity rule), and matched correction classes (21% of 298 unchecked claims).

## Sections

### Opening & conclusion

State the conclusion directly up front: what the evaluation changed in the
config (wording hardened, brief rule added, hooks and harness rule installed)
and why zero lines were deleted (proving dead weight requires sensitive tests
across every model you run).

### 1. Summary of the evidence

Five-row scorecard table pairing each finding, its headline evidence, and what
changed in the configuration.

### 2. Checking which instructions reach the agent

Marker probe across `omp` and Claude Code (scannable loading table + config
footnote) plus unprompted skill triggering (`0/48` for `code`, `1/48` for
`change-framework`).

### 3. Why naive ablation tests could not fail

Sandboxed rig (foregrounding the disk-searching agent), compact 4-row
global-file table showing 7/9 unmeasured rules (`30/30` with no file) plus
600-session skill check, single-model risk (Opus plan labels vs Sonnet), and
broken graders (`p = 0.008` reading vs running).

### 4. Adding temptation pressure so rules can be tested

Three-arm design (`full`, `minus-skill`, `minus-candidates`), temptation dials,
concrete `branch-push-safety` `d2` quote and Opus numbers (`1.00` / `0.11` /
`0.00`), 5-row result table with plain-English headers, and why zero lines were
deleted (36/arm + GPT 6.1 Sol usage limits).

### 5. What changed: sharper prose, git hooks, and a harness rule

Two crisp subsections:
- **Where sharper prose helped:** naming the temptation (review-only `0/5` ->
  `15/15`), blunt close-out wording (`0/5` -> `30/30`), and the subagent-brief
  sentence (after 20/56 real briefs omitted commit identity).
- **Where mechanical checks beat prose:** pre-commit hooks (`5/5` blocked with
  no file vs `5/15` prose), unchecked status claims (`60/60` missed silent
  push; `5/30` vs `0/30`), and `.omp/rules/code-first.md` (`59/59` when fired;
  3-model table; `sed -i`/shell blind spot).

### 6. Running the loading probe yourself

Copy-pasteable `probe.py` commands, trimmed 5-row sample output from
`omp-user-file`, link to `evals/ablation/README.md`, and four testing habits.

### 7. What these tests do not cover & References

Consolidated 4-bullet limits section and descriptive source links.

## Open before publishing

1. Labels: reuse `ai`, `coding-agents`, `llms` (introduced by PR #12) unless
   the author wants a narrower tag.
2. Loading probe version: `omp` is now at `19.x` (measured on `18.22`). Decide
   whether to rerun `probe.py` on `omp 19` before publishing or keep the
   November `18.22` scope explicit.
