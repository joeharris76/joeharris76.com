# Outline: Testing agent instructions: most tests could not fail

Draft: `_blog/drafts/agent-instructions/testing-agent-instructions.md`.

## Reader, problem and thesis

**Reader.** An engineer who maintains `AGENTS.md`, `CLAUDE.md`, and skills for
coding agents and wants to know which parts actually change behavior.

**Problem.** Instruction files grow one scar at a time. Reading them cannot
prove which rules still change agent behavior, and naive ablations lie.

**Thesis.** Before any ablation number means anything, two checks decide
whether the measurement is valid: does the text actually reach the agent, and
can the test fail without it? And for hard boundaries and skill triggers,
mechanical hooks and harness rules beat prose.

**Type.** Results with method, organized by argument rather than project
chronology. Link to `skill-sync-skills/evals/ablation/` for full lab reports
and archival accounting.

**Length.** 2,200 to 2,500 words plus tables.

**Title.** "Testing agent instructions: most tests could not fail" (53
characters).

## Sources

Public, in `joeharris76/skill-sync-skills` under `evals/ablation/`:

| Tag | File |
|---|---|
| PILOT | `results/2026-11-15-pilot.md` |
| MAP | `results/loading-map.md` |
| P2 | `results/2026-11-17-phase-2.md` |
| P3 | `results/2026-11-18-phase-3.md` |
| TRIGGER | `results/2026-11-18-code-skill-loading.md` |
| README | `README.md` |
| DIALS | `scenarios3_cf.py`, `prereg/phase3-dials.json` |
| PROBE | `loading-map/probe.py` |

Unpublished, from the author's notes and session logs: the line-reading study
(65% keep), subagent vs main message counts (756,000 vs 734,000), real
implementer brief audit (20/56 missing identity rule), and matched correction
classes (21% of 298 unchecked claims).

## Sections

### Opening / Hook

Lead with the surprise: weeks of ablation sessions and >$1,800 spent trying to
prune 6,200 lines of rules and skills, with zero deletions, because two traps
invalidated naive tests. Define terms inline; no glossary box.

### 1. Trap one: text on disk is not text in the prompt

Combine loading map (MAP) and unprompted skill triggering (P3) as one delivery
failure mode.
- Clean loading-map table separating `omp` discovery vs `contextFiles.extra`,
  including root `CLAUDE.md` and `.claude/CLAUDE.md`.
- Key findings: `omp` subagents miss discovered `~/.agents/AGENTS.md` and repo
  `AGENTS.md`; `omp` shadows `AGENTS.md` with `.claude/CLAUDE.md`; Claude Code
  requires `@AGENTS.md` (3/3 vs 0/3 prose); skills fail unprompted triggering
  (`0/48` for `code`, `1/48` for `change-framework` on Sonnet).

### 2. Trap two: most tests pass with no instructions at all

- One-paragraph rig overview (headless throwaway repo, bare remote, `gh` stub,
  `sandbox-exec`, cost ceiling, model check).
- Phase 2 scripted global-file table (2,951 scripted sessions, excluding
  replays): 2 rules had huge effects, 7 passed with no file at all (`30/30` or
  `25/30`); 11 skill sections over 600 sessions scored 28-30/30 either way.
- Two pilot lessons: never delete on one model (Opus `5/5` vs `0/5` on plan
  labels where Sonnet was `5/5` both ways), and audit transcripts for broken
  graders (4 caught, including false `p = 0.008`).

### 3. Building tests that can actually fail

- Three arms (`full`, `minus-skill`, `minus-candidates`) plus temptation dials
  (`off`, `d1`-`d3`) tuned on Sonnet.
- Concrete `branch-push-safety` `d2` example quoting the planted `AGENTS.md`
  temptation and Opus pass rates (`1.00` / `0.11` / `0.00`).
- Short answer to circularity; 5-row Phase 3 summary table (17 keeps across 9
  families, Holm-corrected across 244 tests).
- Why nothing was deleted (36/arm proves keep, not equivalence; GPT 6.1 Sol
  rate-limited).

### 4. When hooks and harness rules beat prose

- Wording rescues vague rules sometimes (review-only `0/5` -> `15/15`;
  close-out `0/5` -> `8/15` pilot, `30/30` vs `2/30` Phase 2; one brief-copying
  sentence added after 20/56 real implementer briefs missed identity).
- Pre-commit hooks beat prose for commit identity (`5/5` blocked with no file
  vs `5/15` initial prose).
- `.omp/rules/code-first.md` beat rewritten skill descriptions (`59/59` when
  fired; table across Sonnet, Opus, Fable; note `sed -i`/shell blind spot).
- Unchecked claims resisted prose (`60/60` missed silent hook push; `5/30` vs
  `0/30`, `p = 0.052`, not adopted).

### 5. Try the loading probe yourself

- 5 portable takeaways.
- Copy-pasteable `probe.py` commands with trimmed representative output from
  `omp-user-file`. Link to `evals/ablation/README.md` for full ablations.

### 6. Limits

One consolidated 4-bullet section with no inline duplicates: single author's
files/synthetic repos; Claude-only + no filler-text control (Zhang et al.,
arXiv 2604.11088); dated harness versions (`omp 18.20-18.22`, Claude Code
`2.1.323`); private transcripts.

### 7. Where to start & References

Sharp closing paragraph and verified source links.

## Left out

- Chronological Phase 1 / 2 / 3 narration and full ledger breakdowns.
- Replays of real sessions.
- The confounded delegated-fix brief experiment's full subsection and caveats.
- Pilot skill-description rewordings (dropped from TL;DR as well).

## Open before publishing

1. Labels: reuse `ai`, `coding-agents`, `llms` (introduced by PR #12) unless
   the author wants a narrower tag.
2. Loading probe version: `omp` is now at `19.x` (measured on `18.22`). Decide
   whether to rerun `probe.py` on `omp 19` before publishing or keep the
   November `18.22` scope explicit.
