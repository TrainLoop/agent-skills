---
name: benchmark-loop
description: Run the TrainLoop benchmark loop. Import the tests, score models on them, read the scores, find out why tests failed, and write new training tasks for the failing ones. Use when the user says "score my model", "score these two models", "what does it cost to score", "show the scores", "why did these tests fail", "make tasks for the failing tests", "import my tests", "stop this job", or asks what the pipeline is doing or why a step has not started. Not for a dropped score (why-did-my-model-get-worse) or merged tests (after-the-merge).
---

# Benchmark loop

Score models on the team's own tests, find out why tests fail, and turn the failures into training tasks. The user may want one step only. Do that step, not the whole loop.

## Before you start

- **Team:** if the user is in several, a tool lists them. Ask which one and pass it as `team`.
- **Benchmark:** the tools use the scored benchmark unless you pass `group`, the benchmark's eval group slug. `get_scoring_choices` lists the benchmarks. If there are several and the user named none, ask. `start_pipeline_step` and `request_regeneration` take a `group` only for a benchmark that has Nightly on.
- **Money:** tools that spend or change settings ask first. The first answer has outcome `needs_confirm` and a message. That is a question for the user, never an error. Show them the message, and only after a yes call again with `confirm` set to true and what `confirm_with` holds.
- **Sign-in:** the user should be signed in with their browser. An API key does not get `get_pipeline`, `get_benchmark`, `set_benchmark_source` or `request_regeneration`.

## The loop, in this order

1. **See the source.** `get_benchmark` gives the repository and the ref (the branch) the tests come from.
2. **Change the source**, only when the user wants another repository or branch. Ask which one, then call `set_benchmark_source`. It asks first. With a fixed commit or a tag, eval PRs cannot open pull requests on it. After a change, do step 3.
3. **Import the tests.** `start_pipeline_step` with `benchmark-inventory`.
4. **See the choices.** `get_scoring_choices` gives the benchmarks, the models with their cost per test, and the tests.
5. **Score a model.** `start_scoring_run`, one model per call, on every test or on the tests the user names. Say the cost and ask first. For several models, show every model with its cost and get one yes for the whole set. One scoring run per team goes at a time, so start the next model after the last one has finished. Such a run does not count on the team's score line.
6. **Read the scores.** `get_scores` gives each test's score in each run. While a run is going, `in_progress` says so and counts the tests that have posted a result. Look again every few minutes. If a run ended and posted no score, `get_pipeline` says how it ended.
7. **Find out why tests failed.** `start_pipeline_step` with `failure-analysis`. See the warning below.
8. **Read the reasons.** `get_failure_analysis` gives each round and each test's verdict.
9. **Ask for new tasks.** `request_regeneration` for the tests the user chose. Show them the tests and ask first. Saving the request starts nothing.
10. **Write the tasks.** `start_pipeline_step` with `task-generation` and the same `group`. It asks again before it spends. One run takes a limited number of tests. For a smaller and cheaper run the user can set a lower `cap`. Ask them how many.
11. **See which tasks passed.** Wait until `get_pipeline` shows task generation has ended, then call `get_task_gate`. It gives a few batches a call, newest first. The check starts by itself only while the team's Task pipeline switch is on. If the new batch is not listed and no check is running, start it with `start_pipeline_step` and `task-gate`. It asks before it spends. Read the verdicts once it has ended.
12. **Read a task.** `get_generated_task` reads one proven task. To export tasks as JSONL, read them and write the file on the user's computer. Ask where to save it.

## Failure analysis reads nightly scores

It reads the scored benchmark alone: the tests that failed their latest nightly scoring, and the tests no night has scored. A run you started in step 5 is a comparison and is not read. Do not promise the user an analysis of that run.

A night is the `nightly-evals` step. It and `score-new-tests` cost money: a night scores every active test, and its end can start failure analysis, which opens draft pull requests.

## Follow or stop a job

- `get_pipeline` shows every step, whether it is running, what it waits for and what blocks it.
- `stop_pipeline_job` stops a run that is still going. Use it only when the user asks. It names the run and asks first. A stopped run can lose its work so far, and it starts no next step.
- A stopped `nightly-evals` run is not started again by the schedule that UTC day. A person can still start it by hand.
- A task generation run with its own `cap` stops after that run. The pipeline starts no more task generation by itself. What it left waits for the next scoring night or the next start.

## Do not

Never start training from this skill, and never start a step that prepares it, such as a training dataset build. They are not part of this loop, and training costs money.
