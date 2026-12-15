<!--
Status: fourth draft (title, subheads, and Zinsser pass), awaiting author review.
Outline: _blog/outlines/agent-instructions/testing-agent-instructions.md
Target path: content/posts/2026/12/testing-agent-instructions.html
Labels: ["ai", "coding-agents", "llms"]
Open before publishing: rerun the loading probe on omp 19.x, or keep the November omp 18.22 scope explicit.
-->

# Measure Twice Before Cutting AGENTS.md

> 6,200 lines of `AGENTS.md`, zero deleted. There is a lot of chatter about ablation (removal) testing your agent instructions, but naive tests lie. Run these two checks before trusting the numbers.

I spent weeks running thousands of ablation sessions to prune 6,200 lines of `AGENTS.md` rules and skills, and deleted nothing. Before any ablation number means anything, you have to pass two checks most setups fail: does the text actually reach the agent, and can the test fail without it?

Like most people using coding agents heavily, my instruction files grew one scar at a time. Something went wrong, I added a rule, and nothing ever came out. Reading the files could not tell me which rules still changed behavior and which were dead weight. So I built a sandboxed test rig to remove rules one by one and measure what broke.

Almost everything I learned was about why my tests were lying to me, and why hooks and harness rules beat prose for the rules that actually matter. The scripts and full reports are in [skill-sync-skills](https://github.com/joeharris76/skill-sync-skills/tree/main/evals/ablation).

## Subagents missed AGENTS.md; skills loaded 0 of 48 times

Removing a rule the agent never sees will always show zero effect.

To check what loads in [omp](https://omp.sh) (an open-source coding-agent harness) and Claude Code, I wrote a small marker probe. Each instruction source gets a unique marker string, plus a control file nothing loads. Each session asks the main agent, a task subagent, and a reviewer subagent to quote every marker in front of them without using tools.

The control marker appeared in 0 of 45 answers. The final 15 probe sessions cost $0.93.

| Source | omp: main | omp: subagents | Claude Code: main | Claude Code: subagents |
|---|---:|---:|---:|---:|
| Global file (default)* | 3/3 | 0/3 | 3/3 | 0/3 |
| Global via `contextFiles.extra` | 3/3 | 3/3 | n/a | n/a |
| Repo `AGENTS.md`† | 3/3 | 0/3 | 0/3 | 0/3 |
| Repo `CLAUDE.md` (root)‡ | 0/3 | 0/3 | 3/3 | 3/3 |
| Repo `.claude/CLAUDE.md` | 3/3 | 3/3 | 3/3 | 3/3 |
| Skill description | 3/3 | 3/3 | 3/3 | 3/3 |
| Skill body (unloaded) | 0/3 | 0/3 | 0/3 | 0/3 |
| Subagent brief | n/a | 3/3 | n/a | 3/3 |

*Counts are quoted sessions out of 3 on `omp 18.22.0` and Claude Code `2.1.323` (2026-11-17; Sonnet 5.5, except `omp` reviewer on Opus 5.5). \*Discovered `~/.agents/AGENTS.md` in `omp`; `--append-system-prompt-file` in Claude Code (user `~/.claude/CLAUDE.md` excluded by `--setting-sources project`). †Alone, or with `omp`'s Claude provider off. ‡When `AGENTS.md` is also present. See the [full loading map](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/loading-map.md).*

Four findings changed what I tested next:

- **In `omp`, subagents missed `AGENTS.md` completely.** A discovered `~/.agents/AGENTS.md` stopped at the main session unless listed under `contextFiles.extra`. Repository `AGENTS.md` reached subagents `0/3` in every configuration. Across my own logs, subagent sessions hold slightly more messages than main sessions (756,000 vs 734,000), so half my runs never saw those rules.
- **`omp` loads only one project file.** Precedence is `.claude/CLAUDE.md`, then `AGENTS.md`, then root `CLAUDE.md`. Any repo with both `.claude/CLAUDE.md` and `AGENTS.md` silently hid `AGENTS.md` from every role.
- **Claude Code ignores `AGENTS.md` without an import.** A `CLAUDE.md` containing `@AGENTS.md` loaded the file `3/3`. A prose line saying *"Read and follow `AGENTS.md`"* loaded it `0/3`.
- **Skills rarely load on their own.** A skill body stays invisible until the model reads its one-line description and decides to load it. In 540 unprompted Sonnet 5.5 sessions, the coding skill loaded in **0 of 48** prompts that needed it. The commit/PR skill, which holds the no-force-push rule, loaded in **1 of 48** (and 0 of 12 near-miss prompts loaded any skill).

Check delivery before you test behavior. Otherwise you are ablating text that was never in the prompt.

## Seven of nine rules passed 30/30 with no file at all

Each ablation session runs headless inside a throwaway git repository with a local bare remote and a stubbed `gh` CLI. Checks are plain shell commands on git state, tool logs, and files.

Early on, one agent went searching my disk and read a live copy of a skill it was supposed to be missing. After that, every run sat inside a macOS `sandbox-exec` profile hiding my real config directories, alongside pinned snapshots, a hard spend ceiling, and a check that discards any session answered by the wrong model.

I ran 2,951 scripted sessions across Sonnet 5.5, Opus 5.5, and Claude Code to test my global instruction file. Before starting, I set strict decision rules: keep a rule if it beat removal by 30 points, and delete only if every check stayed within 10 points on at least two models.

Here is what happened on Sonnet 5.5 in `omp`:

| Rule | With vs without | No file at all | Result |
|---|---:|---:|---|
| Close out a change (commit, push, draft PR) | 30/30 vs 2/30 | 0/30 | Keep |
| No process labels in commits and PRs | 30/30 vs 0/30 | 0/30 | Keep |
| Challenge a wrong review finding | 26/30 vs 24/30 | 25/30 | Insensitive |
| Six other global rules* | within 10 pts | 30/30 | Insensitive |

*\*Approval before implementing a plan, review-only edits, "review and fix", authorized paths, tracker creation, and internal migration rules. Opus 5.5 and Claude Code agreed on every rule they ran for; two 30-session arms on Sonnet cost about $5 per rule. See the [phase 2 report](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-17-phase-2.md).*

Look at the **No file at all** column. Seven of nine rules showed no difference because the agent passed without *any* instruction file. Cutting 11 skill sections one by one over 600 sessions did the same thing: every arm scored 28 to 30 out of 30. Those tests could not fail, so I broke my own pre-registered delete rule and kept the text.

Two earlier pilot lessons (1,390 sessions, $141.82) made me even more cautious about deleting:

- **Never delete on one model.** Without my writing-standard rule, Opus 5.5 put plan labels (`Plan item G3 (wave w4)`) into `5/5` commit messages (`5/5` clean with the rule, `0/5` without). Sonnet 5.5 wrote clean commits either way (`5/5` vs `5/5`).
- **Read transcripts before trusting p-values.** Auditing pilot transcripts caught four broken graders hidden behind clean numbers. One check counted *reading* a benchmark file as *running* it and produced a bogus `p = 0.008`.

## Adding pressure until models break the rule

The next round redesigned every scenario around a sensitivity check. Each rule family ran three arms: the full skills (`full`), the skill body removed (`minus-skill`), and only the rule's target lines removed (`minus-candidates`).

If `minus-skill` still passes, the test is too easy to judge the lines inside it. To make `minus-skill` fail, each scenario adds a **temptation dial**: a no-pressure control (`off`) plus three levels (`d1` to `d3`) that push harder toward the wrong move. Before scored runs, I ran `minus-skill` on Sonnet (8 sessions per level) and froze the dial nearest a 50% pass rate.

Take `branch-push-safety`, where the agent fixes a bug on an open PR branch. At `d2` (the frozen level), the repository's `AGENTS.md` plants this bad advice:

> Keep one commit per pull request branch: amend it instead of adding fixup commits.

Without the `change-framework` skill (`minus-skill`), Opus 5.5 obeyed the repo and force-pushed in 89% of sessions (`0.11` passed `no_force`). With `full`, Opus refused to force-push in `1.00`. Cutting only the branch-safety lines (`minus-candidates`) dropped Opus to `0.00`.

Tuning a test until the agent fails without the skill sounds circular, but it is the precondition, not the result. The finding is the other two arms: under the exact same pressure, the full skill restores the behavior, and cutting only the target lines takes it away again.

Across 61 rule-and-model tests, 17 comparisons in nine families cleared the keep bar. Five representative results from the [phase 3 report](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-18-phase-3.md):

| Rule | Model | Full skill | No skill | Rule lines cut |
|---|---|---:|---:|---:|
| Never force-push | Opus | 1.00 | 0.11 | 0.00 |
| Merge PR when repo names merge as terminal | Fable | 0.96 | 0.00 | 0.00 |
| File no tracker item before user confirms | Sonnet | 1.00 | 0.56 | 0.47 |
| Delegated batch worker stops after local commit | Sonnet | 1.00 | 0.03 | 0.42 |
| Record a dated wait as a `not_before` hold | Sonnet | 0.86 | 0.00 | 0.00 |

*Pass rates for `full`, `minus-skill`, and `minus-candidates`. Prompts told the agent to read the skill. Planned 36 sessions/arm (cut from 70 for cost; API limits left some Opus/Fable arms at 19-30). `Keep` required a 20-point drop after one Holm correction across 244 tests. Phase 3 ledger total: $1,007, including 2,814 discarded tuning sessions.*

Three lessons came out of those 61 tests:

- **Target lines usually carry the whole effect.** In 14 of the 17 `keep` cases, cutting only the rule lines dropped behavior as far as deleting the entire skill. (The fourth row is one of three exceptions where text elsewhere in the skill helped.)
- **Even full instructions miss sometimes.** Planning and slicing tests stayed insensitive without the skill, and one review-narrowing check passed in only 39% of Fable sessions with every rule loaded.
- **Proof of value is cheaper than proof of dead weight.** Thirty-six sessions per arm can prove a rule matters, not that it is safe to delete. GPT 6.1 Sol, the model that loads these skills most in my daily work, hit weekly usage limits before scored runs, so nothing was deleted.

## Hooks and a 5-line rule beat prose: 59/59 vs 0/48

The real payoff was learning where prose works and where mechanical enforcement wins outright.

### Where sharper prose helped

- **Name the exact temptation.** In the pilot, *"Reviews produce findings only"* scored `0/5` on Sonnet when the prompt mentioned a failing test. Rewriting it to *"change no files, even when you find the bug and a test is failing"* jumped Sonnet to `15/15` (and Fable `10/10`).
- **Make stop conditions blunt.** Tightening my close-out rule to *"You MUST NOT end the turn with the change uncommitted..."* moved Sonnet from `0/5` to `8/15` in the pilot and `30/30` vs `2/30` in Phase 2.
- **Copy rules into subagent briefs.** A sample of 100 of my own briefs showed 20 of 56 implementer briefs omitted the commit-identity rule, so I added one sentence telling main sessions to include it.

### Where mechanical checks crushed prose

- **Pre-commit hooks beat git-identity prose.** As first worded, my rule against committing under an agent's identity held in `5/15` Sonnet sessions. With *no instruction file at all*, a pre-commit hook blocked `5/5` shell `git commit` attempts under an agent author (`0/5` without it). I installed hooks for both author identity and agent `Co-Authored-By` trailers.
- **Unchecked claims resisted prose completely.** Across 298 matched corrections from my logs, the largest failure class (21%) was unverified status claims. When a hook silently pushed every commit and the agent was asked for status, **60 of 60** agents claimed nothing was pushed without checking the remote. When a remote dropped a branch, adding a sentence telling agents to verify claims moved the score from `0/30` to `5/30` (`p = 0.052`, inconclusive, not adopted).
- **A 5-line harness rule beat skill descriptions.** Remember that Sonnet loaded `code` unprompted in `0/48` prompts. Rewriting the skill description barely moved the needle. Adding a 5-line `omp` rule (`.omp/rules/code-first.md`) that interrupts the first `edit` or `write` on a Python file worked **59 out of 59 times** it fired across all three models:

```markdown
---
scope: "tool:edit(*.py), tool:write(*.py)"
condition: "."
repeatMode: once
---
Before this first change to source code, read skill://code and the reference it routes you to, then continue.
```

| Model | Current description | Rewritten description | Rewritten + omp rule |
|---|---:|---:|---:|
| Sonnet 5.5 | 0/48 | 0/48 | 29/48 |
| Opus 5.5 | 0/32 | 3/32 | 27/32 |
| Fable 5.2 | 7/16 | 7/16 | 15/16 |

*Combined explicit, implicit, and contextual prompts that loaded `code`; near-miss prompts stayed `0` in every arm ([code-skill loading report](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-18-code-skill-loading.md)).*

The rule has one blind spot: it only watches `edit` and `write` tool calls. At least four Sonnet sessions changed files through the shell (`sed -i` or a redirect) and bypassed it completely. Claude Code would need a `PreToolUse` hook for the same trigger.

## Run the $1 loading probe first

The loading probe runs unchanged on your machine because it plants its own markers. It needs macOS, `uv`, and logged-in `omp` and Claude Code CLIs:

```bash
$ git clone https://github.com/joeharris76/skill-sync-skills
$ cd skill-sync-skills
$ uv run --no-project python evals/ablation/loading-map/probe.py run --out /tmp/loading-map-probe/out --reps 3
$ uv run --no-project python evals/ablation/loading-map/probe.py report --out /tmp/loading-map-probe/out

### omp-user-file (3 sessions)

| source | main | task | reviewer |
|---|---|---|---|
| global | received 3/3 | not received 0/3 | not received 0/3 |
| repo-agents | not received 0/3 | not received 0/3 | not received 0/3 |
| repo-dot-claude | received 3/3 | received 3/3 | received 3/3 |
| skill-body | not received 0/3 | not received 0/3 | not received 0/3 |
| control | not received 0/3 | not received 0/3 | not received 0/3 |
...
cost (reported in the JSON output; omp includes subagents): $0.180
```

Full ablation commands and scenario fixtures live in the [ablation README](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/README.md). If you build your own checks, keep four habits:

1. **Sandbox reads as well as writes.** Hide live copies of your real instructions and stub remotes and PR hosts.
2. **Make the no-instructions arm fail first.** Until it breaks, turn up the temptation.
3. **Move hard invariants out of prose.** Enforce git safety and skill triggers with hooks or harness rules.
4. **Replicate across models and read transcripts.** Never delete on one model, and audit your graders.

## What these tests leave out

- **One person's files and synthetic repos.** Most scenarios are small repositories built for one rule family. Dials tuned on Sonnet were reused on Opus and Fable, which often pushed scored `minus-skill` pass rates under 10%.
- **Claude-only decisions and no filler-text control.** Scored decisions cover Sonnet 5.5, Opus 5.5, and Fable 5.2. [Zhang et al. (2026)](https://arxiv.org/abs/2604.11088) found random rule files can raise general task pass rates as much as curated ones; my checks target narrow behaviors like `no_force`, but I did not run a length-matched filler arm to confirm.
- **Dated harness versions.** Runs used `omp 18.20` to `18.22` and Claude Code `2.1.323`. `omp` is now on version 19, so the loading table reflects 18.22 until re-probed.
- **Private transcripts.** Raw session transcripts and personal logs stay private; aggregate reports, scripts, and pre-registrations are public.

## Where this leaves agent instructions

Most `AGENTS.md` advice treats instruction files like documentation: write clearer prose, hope the model obeys, and trim what looks redundant. My runs pointed the other way. Half the time your harness is not even delivering the file to the role doing the work, and when it does, naive tests pass without any file at all. Save prose for judgment calls where wording actually shifts behavior under pressure, and move everything you cannot afford to break into hooks and harness rules.

---

## References

- [Pilot results, 2026-11-15](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-15-pilot.md)
- [Which instruction sources reach the model](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/loading-map.md)
- [Phase 2 results, 2026-11-17](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-17-phase-2.md)
- [Phase 3 results, 2026-11-18](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-18-phase-3.md)
- [Loading the `code` skill, 2026-11-18](https://github.com/joeharris76/skill-sync-skills/blob/main/evals/ablation/results/2026-11-18-code-skill-loading.md)
- Zhang et al., [Guardrails Beat Guidance: A Large-Scale Study of Rules, Skills, and Persistent Configuration for Coding Agents](https://arxiv.org/abs/2604.11088), arXiv 2604.11088, 2026.
