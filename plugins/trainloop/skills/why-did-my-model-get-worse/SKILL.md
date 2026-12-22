---
name: why-did-my-model-get-worse
description: Find out why a model's score dropped on a TrainLoop benchmark. Compare two scoring runs that already exist, test by test, name the tests that got worse, and read why they failed. Only reads, never starts a job. Use when the user says "why did my model get worse", "the score dropped last night", "which tests got worse", "what changed between these two runs", or "is the new model worse than the old one". Not for starting a scoring run or failure analysis: that is benchmark-loop.
---

# Why did my model get worse

Compare two scoring runs, list the tests that dropped, and give the reason where TrainLoop has one. This skill only reads, so it costs nothing on TrainLoop.

## Before you start

- **Team:** if the user is in several, a tool lists them. Ask which one and pass it as `team`.
- **Benchmark:** the tools use the scored benchmark unless you pass `group`, the benchmark's eval group slug. If there are several and the user named none, ask.
- **Sign-in:** an API key works here too. It is only not told whether a scoring run is going.

## Steps

1. **Pick the two runs.** Call `get_scores`. `runs` lists the full runs, newest first. Each has its number (1 is the newest), model, harness, kind (nightly, comparison or pushed), score, date and test count.
   - One answer holds the 10 newest runs. Pass `limit` (50 at most) for more, or `next_run_offset` as `run_offset` for older ones.
   - If the user named two models, take the newest full run of each. If they said "last night", take the newest nightly run and the nightly run before it.
   - Tell the user which two runs you compare, with their models, kinds and dates. If only one run exists, say so and stop.
2. **Check that the comparison is fair.** Look at the model, the harness, the kind and the test count of both runs. Say every difference before you give any number. Two nightly runs can be of two models. If `in_progress` names a job, results are still arriving: say so.
3. **Compare test by test.** `tests` lists each test with its `results`: one per run, named by the run's number, with a score and a status (completed or failed).
   - Use only the tests that have a result in both runs. A test with no result in a run was not in it, or did not finish. That is not a drop: list it apart.
   - If `next_test_offset` is set, call again with `test_offset` set to it and the same `limit` and `run_offset`, until it is null.
   - A run's `score` is TrainLoop's number over that run's own tests. Give both scores as they are. Beside them give your own count over the shared tests: how many dropped, rose and stayed, and the mean before and after. Say that the mean is yours.
4. **List what dropped**, the biggest drop first. Also say how many tests got better.
5. **Read the reasons.** Call `get_failure_analysis` with the same `group`. A test shows under its last round only, with a verdict, a reason and a tag. The verdict inconclusive means the round could not judge it. Each round has its `started_at`. When an answer does not hold everything, its `message` says which call reads the rest.
6. **Look for a pattern.** Do the dropped tests share a verdict, a tag or a kind of task? Say what the evidence shows, and say plainly when it is a guess.

## What a failure analysis round covers

A round reads nightly scoring alone: the tests that failed their latest night, and the tests no night has scored. It never reads a comparison run. So:

- If the worse run is a nightly run, a reason from a round that started after that night is about that night, unless a newer night ran since.
- If the worse run is a comparison or a pushed run, no round has read it. A reason then tells why the test failed in a night, maybe with another model. Say so, and do not call it the cause of this drop.
- A round that started before the worse run cannot explain it.
- A test under no round was not judged: `not_judged` counts those.

## What to tell the user

Give a short answer first: the two scores, how many shared tests dropped and rose, and the main cause if there is one. Then one table:

| Test | Before | After | Why |
|---|---|---|---|

Write "not analyzed" where no reason fits this run. `score_format` says how to show a score: with `percent`, 0.5 is 50%.

## Careful with small changes

One run of a test can pass or fail by luck. When only a few tests moved, say that the drop may be noise. `reruns` on a test are its three newest redos, which are in no full run. They can show whether the test flips.

## What to do next

Offer one next step. Each costs money, so do not start it from this skill:

- Score the dropped tests again: the benchmark-loop skill.
- Get reasons for the failures: failure analysis, also in benchmark-loop.
- Turn a bad run into a new test: the bad-run-to-test skill.
