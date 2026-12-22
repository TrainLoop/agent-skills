---
name: after-the-merge
description: Follow the tests of a merged eval pull request through the TrainLoop pipeline, from the import to their first scores, the failure analysis and what follows. Say where they are now, what they wait for and what comes next. Use when the user says "I merged the PR, what happens now", "where are the scores for my new tests", "did my merged tests get scored", "is my new test in the benchmark yet", or "did the model get better on the new tests". Not for a pull request that is not merged yet: that is bad-run-to-test.
---

# After the merge

Tell the user where their merged tests are, and why the next step has not started. From the merge to the scores can take days. This skill reads. It starts a step only when the user asks, and it never starts training.

Answer in one line each: where it is now, what it waits for, what comes next. Show the table only if the user asks.

## Before you start

- **Which tests:** ask, unless this conversation already has them. With the review ids, `get_eval_prs` gives each review's test (`test_name`, `eval_slug`).
- **Team:** if the user is in several, a tool lists them. Ask which one and pass it as `team`.
- **Benchmark:** merged eval tests go into the scored benchmark, which the tools use when `group` is left out.
- **Sign-in:** the user should be signed in with their browser. No API key gets `get_pipeline`, so with a key you can say which stage is done, not what a step waits for or whether a run is going. A read-only key also gets no `get_scoring_choices` and starts no step.

## Find where it is

Call `get_pipeline`, then stop at the first stage that is not done:

| Stage | The step | What starts it by itself | Done when |
|---|---|---|---|
| 1. Merged | none | a person merges | `get_eval_prs` shows `episode_state` merged, or the user says so |
| 2. Imported | `benchmark-inventory` | the merge | `get_scoring_choices` lists the test |
| 3. First score | `score-new-tests` | the end of the import | `get_scores` with `tests` shows a result |
| 4. Scoring night | `nightly-evals` | the clock | a nightly run in `get_scores` has the test |
| 5. Failures explained | `failure-analysis` | the end of a scoring night | `get_failure_analysis` has a verdict for the test |
| 6. Later steps | the ones `get_pipeline` lists after these | the pipeline | `get_pipeline` shows they have ended |

Also:

- A review with status done and an `outcome_reason` was dropped. It has no test. Pass on the reason.
- `score-new-tests` scores only the tests no night has scored. A night scores every active test.
- Failure analysis does not start by itself after `score-new-tests`, only after a night. It reads the night's new tests and the tests it failed.

## Why a step has not started

For each step `get_pipeline` gives `progress` (how much waits), `starts_at` (how much must wait before it starts by itself), `unit` (what that number counts), `running`, `last_run` and `blocked`.

- **Not enough waits.** `score-new-tests` can wait for a few new tests. Give both numbers.
- **`starts_at` is 0.** Waiting work never starts that step. On `nightly-evals` the number is hours since the last scoring run, and the clock starts at most one night per UTC day.
- **It is blocked**, for example switched off by the team. Pass on what `blocked` says.
- **The last run failed.** The pipeline tries again by itself later.
- **It runs.** Offer to look again in a few minutes.

Then offer to wait, which costs nothing, or to start the step now. Start only after the user asks: call `start_pipeline_step` with `step`. A start by hand runs on whatever waits, whatever `starts_at` is. Pass `group` only on `nightly-evals`, `failure-analysis` and `task-generation`. The answer says started, nothing_waiting or refused, with the reason in `detail`.

A step that spends answers `needs_confirm` with a message. That is a question for the user, never an error. Show it, and after a yes call again with `confirm` set to true and what `confirm_with` holds.

Before the yes, say that a step's end can start the next step: a night's end can start failure analysis, which opens draft pull requests, and later steps can lead to a paid training run when the team's Training switch is on.

Never start training from this skill, and never start a step that prepares it, such as a training dataset build. Training costs money.

## Did the model get better?

1. **Before:** the first score of the new tests, from `get_scores` with `tests`.
2. **After:** a later run of the new model on the same tests, also from `get_scores`.
3. For a training run that completed, `get_training_run` can give `eval_change`. It covers only some of the tests, maybe not the new ones. Give `change` as it is, and never work it out from `latest_night_score`. When `eval_change` is null, pass on `note`. When `change` is null, there was no night to compare with.

Compare the same tests only. With no later run, say there is nothing to compare yet.
