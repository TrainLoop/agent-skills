---
name: bad-run-to-test
description: Turn an AI agent run that went wrong into an eval test on TrainLoop, and open the pull request with the test. Use when the user gives LangSmith run ids or links, or Workbench chat ids, and says what was wrong, for example "turn this bad run into a test", "this email is too long, make sure it stops", "make an eval from this run", or asks "where is my PR?" for such a test. Also use it when the user says "mark this run as good".
---

# Bad run to test

Find the first mistake in a run, write down the rule the agent broke, and let TrainLoop build an eval test from it. The test arrives as a pull request on the team's own repository.

## What you need from the user

- The runs: LangSmith run ids or links, or Workbench chat ids (`sesn_...`).
- What they wanted instead. If they did not say, ask. Never invent it.
- The team, only if they are in several. When a tool lists the teams, ask which one and pass it as `team`.

## Steps

1. **Find the runs.** Call `find_trajectories` with every id, up to 20: LangSmith ids or links in `langsmith_run_ids`, chat ids in `workbench_chat_ids`. Show what was found and what was not. If nothing was found, stop and ask. A LangSmith run can be found only if it was sent through the TrainLoop gateway with the `X-Langsmith-Run-Id` header.
2. **Read each run.** Call `view_trajectory` with the run's `conversation_id`. It reads a few turns at a time. Follow `next_offset` until you reach the turn where the bad output shows. Each turn has a `turn_id`.
3. **Find the first mistake.** From that turn, read backward to the first turn where the agent went wrong: a choice or a message that later turns copied or built on. A long email at turn 8 may only repeat a long draft from turn 3. Then turn 3 is the first mistake, and a test that starts at turn 8 already carries the bad history. Say which turn it is and why, with turn numbers.
4. **Fill the form** for each run. Every field is needed:

   | Field | What goes in |
   |---|---|
   | `first_mistake_turn_id` | The turn where the agent first went wrong |
   | `shows_at_turn_id` | The turn where the bad output shows. It may be the same turn |
   | `what_went_wrong` | 1 to 3 sentences: the first mistake and how it led to what shows, with turn numbers |
   | `check` | What the test must check, as ONE rule |
   | `good_example` | The output the user wanted, in full |

5. **Show the filled form and wait.** Ask the user to confirm or correct it. Save nothing before they answer. Also say this before you save: on a team whose Eval PRs job has a "Starts at" above 0 on the Pipeline page, saving a review can start the eval PR run by itself, and that run builds every review that waits.
6. **Save it.** Call `review_trajectory` once per run with the `conversation_id`, verdict `bad` and the form. The review goes on the first-mistake turn. The answer gives the review id. If the turn already had a review, that review is kept and the form is added to it as a comment. Tell the user when that happened.
7. **Start the pull request.** Ask first, because it costs model calls. Then call `start_eval_prs` with exactly the review ids from step 6 (1 to 20) and no others. If it answers that a run is already going, start nothing more: the review is built by that run or the next one, and `get_eval_prs` follows it. If the start is refused, pass on the reason and do not retry.
8. **Say when it comes.** The pull request takes about 20 to 60 minutes. Nothing shows until it is open. The user can ask "where is my PR?" at any time.

A run can have reviews on several turns. TrainLoop still builds one test per run, and starts it just before the earliest first mistake.

## "Where is my PR?"

Call `get_eval_prs` with the same review ids. Say if the run is still going, finished or failed, and give the pull request's link and the tests in it once they exist. If a review was dropped, pass on the reason, and name the existing test when it already covers the rule. If the pull request is late, `get_pipeline` shows every stage of the team's pipeline and what blocks it.

A person on the team reviews and merges the pull request. You cannot merge it. TrainLoop scores the model on the merged tests later, on its own schedule. That takes days.

## A run that did well

Call `review_trajectory` with verdict `good`, `turn_id` (the turn that shows the good work, or the last turn when the whole run went right) and `what_was_right` (one sentence). Send none of the form fields. Show the user that sentence before you save it.
## Do not

- Put the mistake on the turn where it shows without reading backward first.
- Write two rules in one `check`. Ask which one matters most.
- Start eval PRs for reviews the user did not ask for.
