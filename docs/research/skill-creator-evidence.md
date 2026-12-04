# What evidence does Anthropic’s skill-creator collect?

Source trace, not a benchmark run. Pinned upstream: [`anthropics/skills` at `c82f95bc9d46711013adb11f692bcd915f559ce0`](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator).

## Performance test: did the skill improve the result?

1. **Pair the task, not the routing decision.** The user reviews 2–3 realistic prompts. `evals/evals.json` records each prompt, expected output and optional input files. Two independent subagents get the same task and inputs: one is explicitly given the skill path; the baseline gets no skill for a new skill, or a snapshot of the old version for a revision. Each saves its deliverables separately. This compares work under assigned conditions, not spontaneous skill selection. [Task protocol][task]
2. **Grade the work.** While runs execute, the author records verifiable assertions in the eval set and `eval_metadata.json`. A grader inspects transcript *and* artifacts, using scripted checks where possible. `grading.json` records each expectation’s `text`, `passed` and `evidence`; graders also flag weak assertions and missed outcomes. Subjective quality can be left to the reviewer. [Protocol][grading] · [Grader instructions][grader]
3. **Keep the evidence behind the average.** `timing.json` captures tokens and elapsed time from the completion notification. `benchmark.json` / `.md` summarize assertion pass rates, time and tokens by configuration (mean, standard deviation and deltas). At this revision the aggregator looks for `run-*/grading.json`, not just a grade directly under each configuration, and can fall back to output **characters** for “tokens.” The latter is not billing evidence. [Protocol][grading] · [Aggregator][aggregate]
4. **Human review and cost.** The viewer shows prompts, artifacts, grades and prior-iteration outputs alongside the benchmark; per-run comments return in `feedback.json`. Blind A/B judging by another agent is optional. For *N* cases run once per condition, that is *2N* executor sessions per iteration; separate per-run graders add *2N* more, or grading can be inline. A tool-using session is not one fixed-price model call. [Review][review] · [Grading][grading] · [Blind comparison][blind]

## Selection test: did this description trigger?

- **Labels and baseline.** The user can edit and relabel about 20 `{query, should_trigger}` examples, including ambiguous positives and close negatives. The original description (or an override) is the starting comparison; subsequent trials change the description, not the task output rubric. [Query review][queries] · [Loop][loop]
- **Observable.** For each trial Python writes a uniquely named description stub in the project’s `.claude/commands/`, runs the raw query via `claude -p` and watches streaming tool events. An early `Skill` or `Read` naming that stub counts as a hit; another first tool or timeout can yield a miss. The probe stops and removes the stub. It does not grade a completed task. JSON reports hit count, runs, rate and pass per query: by default a positive needs at least 2/3 hits; a negative passes with at most 1/3. [Probe and scoring][probe]
- **Repetitions and cost.** The loop splits by label (roughly 60:40 train/test), tests every candidate on both sets, rewrites from train results only, and stops on all train passes or its iteration limit. Its JSON history and HTML report compare iterations; `best_description` maximizes test passes, so that set selects a version rather than independently validating the winner. At 20 queries × 3 trials × 5 iterations, a full loop launches 300 probe CLI sessions, plus four rewrite sessions (each can add one shortening call). These are launch counts, not measured API usage. [Loop][loop] · [Defaults and reporting][report] · [Rewriter][rewrite]

**What transfers.** Matched baselines, artifact-based checks, human comments, labeled near-misses and repeated trials do not depend on Claude. The subagent notifications, command discovery and streamed `Skill`/`Read` signal do. Anthropic’s Claude.ai instructions omit baselines, benchmarking and CLI optimization without those facilities; Cowork can use a static review page. [Host differences][hosts]

**Limit on neighboring skills.** A near-miss can show that the target stayed unused. It cannot distinguish “the right neighbor won” from “an unrelated tool ran” or “no skill was used.” The probe neither fixes a roster of competitors nor records their identities: even if other skills are visible in the project, its label and result concern only the target. This is evidence about one description on these queries, not a ranking or confusion matrix for an installed collection. [Query labels][queries] · [Detector and result schema][probe]

[task]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L141-L197
[grading]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L199-L236
[grader]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/agents/grader.md#L5-L84
[aggregate]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/aggregate_benchmark.py#L98-L224
[review]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L237-L280
[blind]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L325-L331
[queries]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L337-L373
[probe]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_eval.py#L35-L272
[loop]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_loop.py#L24-L241
[report]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_loop.py#L244-L337
[rewrite]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/improve_description.py#L144-L185
[hosts]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md#L420-L455
