# Outline: 6,200 Lines of AGENTS.md, Zero Deleted: Why Ablations Lie

Draft: `_blog/drafts/agent-instructions/testing-agent-instructions.md`.

## Reader, problem and thesis

**Reader.** An engineer who maintains `AGENTS.md`, `CLAUDE.md`, and skills for
coding agents and wants to know which parts actually change behavior.

**Problem.** Instruction files grow one scar at a time. Reading them cannot
prove which rules still change agent behavior, and naive ablations lie.

**Thesis.** Before any ablation number means anything, two checks decide
whether the measurement is valid: does the text actually reach the agent, and
can the test fail without it? For hard boundaries and skill triggers,
mechanical hooks and harness rules beat prose.

**Type.** Results with method, organized by argument and two-tier layout
(short plain-English claims in the narrative; test parameters and sample notes
in compact footnotes under each table). Link to
`skill-sync-skills/evals/ablation/` for full lab reports.

**Length.** 2,000 to 2,400 prose words plus tables.

**Title.** "6,200 Lines of AGENTS.md, Zero Deleted: Why Ablations Lie" (57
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

Unpublished, from the author's notes and session logs: subagent vs main message
counts (756,000 vs 734,000), real implementer brief audit (20/56 missing
identity rule), and matched correction classes (21% of 298 unchecked claims).

## Sections

### Opening / Hook

Lead with the surprise: weeks of ablation sessions trying to prune 6,200 lines
of `AGENTS.md` rules and skills, with zero deletions, because two checks
invalidated naive tests. Define terms inline; no glossary box.

### 1. Subagents missed AGENTS.md; skills loaded 0 of 48 times

Combine loading map (MAP) and unprompted skill triggering (P3) as one delivery
failure mode.
- Scannable loading-map table with short row labels and config footnote below.
- Key findings: `omp` subagents miss discovered `~/.agents/AGENTS.md` and repo
  `AGENTS.md`; `omp` shadows `AGENTS.md` with `.claude/CLAUDE.md`; Claude Code
  requires `@AGENTS.md` (3/3 vs 0/3 prose); skills fail unprompted triggering
  (`0/48` for `code`, `1/48` for `change-framework` on Sonnet).

### 2. Seven of nine rules passed 30/30 with no file at all

- Short rig overview foregrounding the agent that searched disk to read a live
  skill copy, plus `sandbox-exec`, snapshots, spend ceiling, and model check.
- Compact 4-row Phase 2 global-file table (2,951 scripted sessions; collapses 6
  identical `within 10 pts | 30/30` rows into one footnoted row) + 600-session
  skill-section check.
- Two pilot lessons: never delete on one model (Opus `5/5` vs `0/5` on plan
  labels where Sonnet was `5/5` both ways), and audit transcripts for broken
  graders (4 caught, including false `p = 0.008`).

### 3. Adding pressure until models break the rule

- Three arms (`full`, `minus-skill`, `minus-candidates`) plus temptation dials
  (`off`, `d1`-`d3`) tuned on Sonnet.
- Concrete `branch-push-safety` `d2` example quoting the planted `AGENTS.md`
  temptation and Opus pass rates (`1.00` / `0.11` / `0.00`).
- Short answer to circularity; 5-row Phase 3 table with plain-English headers
  (`Full skill`, `No skill`, `Rule lines cut`) and method footnote below.
- Three short takeaways: 14/17 target-line drops, 39% Fable floor, why nothing
  was deleted (36/arm + GPT 6.1 Sol usage limit).

### 4. Hooks and a 5-line rule beat prose: 59/59 vs 0/48

Two crisp subsections for scanability:
- **Where sharper prose helped:** naming the temptation (review-only `0/5` ->
  `15/15`), blunt close-out wording (`0/5` -> `8/15` pilot, `30/30` vs `2/30`
  Phase 2), and brief-copying sentence after 20/56 real briefs missed identity.
- **Where mechanical checks crushed prose:** pre-commit hooks (`5/5` blocked
  with no file vs `5/15` prose), unchecked claims (`60/60` missed silent push;
  `5/30` vs `0/30`, `p = 0.052`), and `.omp/rules/code-first.md` (`59/59` when
  fired; 3-model table; note `sed -i`/shell blind spot).

### 5. Run the $1 loading probe first

- Copy-pasteable `probe.py` commands with trimmed 5-row sample output from
  `omp-user-file`. Link to `evals/ablation/README.md` for full ablations.
- Four portable testing habits.

### 6. What these tests leave out

One consolidated 4-bullet section with no inline duplicates: single author's
files/synthetic repos; Claude-only + no filler-text control (Zhang et al.,
arXiv 2604.11088); dated harness versions (`omp 18.20-18.22`, Claude Code
`2.1.323`); private transcripts.

### 7. Where this leaves agent instructions & References

Strong non-repetitive conclusion (matching Astra's closing rhythm) and verified
source links.

## Left out

- Chronological Phase 1 / 2 / 3 narration and full ledger breakdowns.
- Replays of real sessions.
- The confounded delegated-fix brief experiment's full subsection and caveats.
- Pilot skill-description rewordings.

## Open before publishing

1. Labels: reuse `ai`, `coding-agents`, `llms` (introduced by PR #12) unless
   the author wants a narrower tag.
2. Loading probe version: `omp` is now at `19.x` (measured on `18.22`). Decide
   whether to rerun `probe.py` on `omp 19` before publishing or keep the
   November `18.22` scope explicit.
