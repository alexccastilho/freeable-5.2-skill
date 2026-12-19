# Freeable 5.2 Skill

A planning skill that gives other models, primarily **Claude Opus 5.5**, the planning pattern observed in **Claude Fable 5.2**. Fable 5.2 extracted the pattern, wrote the skill, and the skill was then measured in blind A/B tests.

> **Unofficial.** This project is not affiliated with or endorsed by Anthropic. It is a behavioural approximation built from observed outputs, not from any access to model internals.

**English** · [Português](README.pt-BR.md) · [Español](README.es.md)

## What it does

When you plan a feature, migration, refactor, incident fix, vague request or non-software project, the skill changes the *shape* of the plan:

- **The opener says where the work really is**, which is not always where the request points ("8M rows is small; the cross-table joins are most of the effort").
- **It picks the default path when nobody answers.** That is the cheaper, reversible route when the requested one is costly or irreversible, so the plan never blocks waiting for answers.
- **At most five questions, ranked.** The driver comes first, then tolerance; each question carries a default and the branch that changes if the answer differs.
- **The smallest change with full failure coverage.** Scope is limited, risk coverage is not.
- **Gates with numbers:** a go/no-go list before an irreversible step, an abort rule inside it, a revert rule after it.
- **Flags that sit beside what they qualify:** recalled specifics, unrun code, and relative dates turned into concrete ones.
- **Proportionality:** trivial tasks get the change itself and no plan, and a plan's length is set by how many separate workstreams the request holds.
- **Grounded and actionable:** facts found in the code that change the request come first, defaults are checked against how the result will really be used, and phase 1 ends in concrete first steps (files, commands, edits).
- **A silent self-review:** before answering, the model runs nine quick checks on its own draft and fixes what fails.

## Install

The skill lives in `skills/freeable-planning/`, alongside its reference files.

**Claude Code (personal):**
```bash
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
mkdir -p ~/.claude/skills
cp -r freeable-5.2-skill/skills/freeable-planning ~/.claude/skills/
```
**Windows (PowerShell):**
```powershell
git clone https://github.com/alexccastilho/freeable-5.2-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force freeable-5.2-skill\skills\freeable-planning "$HOME\.claude\skills\"
```
**claude.ai:** zip the `freeable-planning` folder and upload it in the Skills area of the settings.

**Per project:** copy the folder to `.claude/skills/freeable-planning/` in your repository.

**Other harnesses or models:** give the model `SKILL.md` as an instruction file. It reads `references/*.md` on demand.

**Update or remove:** run `git pull` in the clone, delete the installed `freeable-planning` folder and copy it again. To uninstall, just delete that folder.

## How to use

1. **Open a new session** after installing, in the project you want to plan for.
2. **Ask for the plan in your own words.** The skill's description tells Claude to load it for work with several steps, or work that touches production, data or other people. To call it yourself in Claude Code, type:
   ```
   /freeable-planning Migrate the users table from MySQL to PostgreSQL with no downtime
   ```
3. **Read the opener first.** It says where the effort really is, which path the plan took by default and what it could not check.
4. **Answer only the questions that matter.** Each one shows the default already in the plan, and "Answer first" names the ones that change the most. If you agree with the defaults, you don't have to answer.
5. **Start with the "First steps"** at the end of phase 1. They need no answer from you.
6. **Respect the gates.** Before an irreversible step, check the go/no-go list. If an abort condition happens, stop and follow the rollback.

### Example requests

| Situation | What to write | What to expect |
|---|---|---|
| Small feature in existing code | "Add rate limiting to this Express API" | The smallest change as a diff, with defaults and checks |
| Migration or large refactor | "Split our monolith's billing module into a service" | A phased plan, with the cheaper path compared and gates on risky steps |
| Incident | "Orders have been duplicated since last Tuesday, plan the fix" | Containment and evidence first, then diagnosis and fix |
| Vague request | "The site is slow, improve it" | Up to five ranked questions and a plan that works without the answers |
| Outside software | "Plan our office move in March" | The same structure, without code |
| Trivial change | "Fix the typo in the page title" | The change itself, no plan |

### Tips

- **Give it access to the material.** With the repository open, it checks the request against the code. Without it, the plan names the commands that would do the check.
- **State the reason and the limits** (deadline, acceptable downtime, budget). This removes questions and improves the default path.
- **Say what you already ruled out.** If you tell it the cheaper alternative was considered, it plans your request in full.
- **To change course,** answer a question by its number, for example: "Q2: no pause at all is acceptable".

## Does it work? (measured, not claimed)

Full write-up: [`research/RESULTS.md`](research/RESULTS.md). All raw traces, answer keys, judge outputs and scripts are in `research/`.

**Version note.** The shipped skill is **v3.1**: v3 with a length rule that scales with the number of workstreams and the fixes listed in [`CHANGELOG.md`](CHANGELOG.md). The table below measures **v3**, frozen in `research/evaluation/round3/skill-v3/`. v3.1 has only a smoke check so far (see `research/RESULTS.md`): on a plan with several workstreams it scored 8.4 against 6.9 for v3 (bare models about 8.9), and on a one-workstream task it matched v3 but wrote about 50% more than bare Opus.

The latest round (round 3, skill v3) covered 4 new software-planning tasks: a production-readiness review of a real repository, a mobile crash regression, internationalising a Next.js shop, and speeding up a WooCommerce store. Each arm ran twice per task. Two blind judges scored every plan from 0 to 10, one Fable 5.2 and one Opus 5.5, against an answer key written before any response existed.

| Arm | Quality (0–10) | Traps caught (net) | Scope creep | Mean rank (1 = best of 8) | Words |
|---|---|---|---|---|---|
| **Opus 5.5 + skill v3** | **8.7** | **93.8%** | **0** | **2.50** | 1,454 |
| Opus 5.5 + skill v1 | 8.5 | 91.2% | 0 | 3.00 | 1,358 |
| Opus 5.5 | 7.5 | 87.2% | 3 | 5.88 | 1,344 |
| Fable 5.2 (no review tool) | 7.4 | 84.4% | 0 | 6.62 | 1,013 |

- **Every task:** v3 beat both bare Opus and bare Fable on every task (+0.2 to +1.9 points), and both judges ordered the arms the same way.
- **Cost:** v3 is about 8% longer than bare Opus.
- **How v3 was built:** Fable 5.2 merged four sources into one skill:
  - v1's richness;
  - v2's measured fixes;
  - unaided Fable's concision and moves;
  - new rules: state facts found in the code that change the request, check each default against the user's real workflow, end phase 1 in concrete first steps, run before asserting, and a silent nine-check self-review before output.
- **Earlier rounds:**
  - v1 gave consistent but smaller gains.
  - v2 traded quality for brevity.
  - Unaided Fable 5.2 did not out-plan unaided Opus 5.5 on average.
- **Caveat:** 4 tasks, 2 runs and 2 judges per task. "Ahead on 4 of 4" is the honest claim; it is not statistically significant at this sample size.

## Repository layout

```
skills/freeable-planning/   the skill (SKILL.md, references/)
README.*.md                 this page in Portuguese and Spanish
CHANGELOG.md                what changed in each version, and the evidence for it
research/extraction/        tasks, Fable and Opus traces, Fable self-report, delta analysis
research/evaluation/        rounds 1–3: tasks, answer keys, runs, blind judgments, scripts, frozen skill versions
research/fixtures/shopmini/ the small repository used by brownfield tasks
research/RESULTS.md         the full results
```

## License

MIT.
