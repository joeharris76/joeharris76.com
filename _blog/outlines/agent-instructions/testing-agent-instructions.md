# Outline: Measure Twice Before Cutting AGENTS.md

Draft: `_blog/drafts/agent-instructions/testing-agent-instructions.md`.

## Reader, problem and thesis

**Reader.** An engineer who maintains `AGENTS.md`, `CLAUDE.md`, and skills for
coding agents and wants to know which parts actually change behavior.

**Problem.** Instruction files grow unchecked, and basic removal tests fail
silently when text never reaches the agent or easy tasks pass on their own.

**Thesis.** Before cutting any line based on a removal test, verify two things:
the text actually reaches the agent, and the test fails without it. Save prose
for judgment calls whose wording holds up under pressure, and move hard
boundaries and skill triggers into git hooks and harness rules.

**Type.** Inverted-pyramid engineering report: conclusion and evidence summary
up front, followed by one unified, plain-English narrative with imperative
reader-facing section headers and concrete inline examples. Link to
`skill-sync-skills/evals/ablation/` for full lab reports.

**Length.** 1,500 to 1,900 words plus tables.

**Title.** "Measure Twice Before Cutting AGENTS.md" (38 characters).

## Sources

Public, in `joeharris76/skill-sync-skills` under `evals/ablation/`:

| File | Covers |
|---|---|
| `results/loading-map.md` | Instruction delivery across `omp` and Claude Code roles |
| `results/2026-11-15-pilot.md` | Initial rule, rewording, and commit-hook tests |
| `results/2026-11-17-phase-2.md` | Global instruction ablations and unchecked-claim tests |
| `results/2026-11-18-phase-3.md` | Pressure-tested skill-section ablations and trigger eval |
| `results/2026-11-18-code-skill-loading.md` | `code` skill description rewrite vs `.omp/rules/code-first.md` |
| `README.md`, `scenarios3_cf.py`, `loading-map/probe.py` | Rig, temptation prompts, and probe CLI |

Unpublished, from the author's notes and session logs: subagent vs main message
counts (756,000 vs 734,000), real implementer brief audit (20/56 missing
identity rule), and matched correction classes (21% of 298 unchecked claims).

## Sections

### Opening & conclusion

State the conclusion directly up front: what the evaluation changed in five
concrete ways, and why zero lines were deleted.

### 1. Summary of the evidence

Tight five-row scorecard table pairing each finding, its headline evidence, and
what changed.

### 2. Check which instructions actually reach the agent

Marker probe (`Yes`/`No` loading table) plus unprompted skill triggering (`0%`
for `code`, `2%` for `change-framework`).

### 3. Each test must be proven to fail, first

Throwaway sandbox rig (`sandbox-exec`), basic unverified global-file tests
passing even without `AGENTS.md`, single-model risk (Opus plan labels vs
Sonnet), and broken graders (`^\[bash\].*bench\.py`).

### 4. Good tests tempt the agent to break a rule

Three-version comparison (full skill, no skill, rule lines cut), concrete
`branch-push-safety` amend quote and Opus results (`11%` -> `100%` -> `0%`),
compact 3-row table, and why zero lines were deleted (GPT 6.1 Sol usage limit).

### 5. Mechanical checks beat different wordings

- **Where blunter wording still helped:** telling the agent explicitly what to
  ignore (`calc.py`), blunt close-out wording, and the subagent-brief sentence.
- **Where hooks and harness rules won outright:** `pre-commit`/`commit-msg`
  hooks, unchecked status claims, and `.omp/rules/code-first.md` (`100%` of 59
  triggered runs; 3-model `%` table; `sed -i` blind spot).

### 6. Run the loading probe yourself

Copy-pasteable `probe.py` commands, trimmed sample output, and link to the
ablation README.

### 7. What these tests do not cover & References

Three one-sentence limit bullets and descriptive source links.

## Open before publishing

1. Labels: reuse `ai`, `coding-agents`, `llms` (introduced by PR #12) unless
   the author wants a narrower tag.
2. Loading probe version: `omp` is now at `19.x` (measured on `18.22`). Decide
   whether to rerun `probe.py` on `omp 19` before publishing or keep the
   November `18.22` scope explicit.
