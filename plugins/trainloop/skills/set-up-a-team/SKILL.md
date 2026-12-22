---
name: set-up-a-team
description: Set up a new team on TrainLoop. Add the benchmark from GitHub, save where eval PRs write tests, save the client names to remove, pick the model to score, set plain environment variables, choose when steps start by themselves, and add people. Use when the user says "set up my team on TrainLoop", "add my benchmark", "connect my repo", "change the default model", "set an environment variable", "change when this step starts", or "add these people to my team".
---

# Set up a team

Do the steps in this order for a new team. For a team that already works, do only the step the user asked for.

## Before you start

- The user must be **signed in with their browser**. An API key cannot use these tools.
- **The GitHub App comes first.** The user links it on the website, under Settings, GitHub App. No tool can do that. Ask if it is done.
- If the user is in several teams, ask which one and pass it as `team`.
- Most of these tools ask first. The first answer has outcome `needs_confirm` and a message, and nothing is changed. That is a question for the user, never an error. Show the message, and only after a yes call again with `confirm` set to true and what `confirm_with` holds.
- These ask first: `add_benchmark`, `set_repository_layout`, `set_default_model`, `set_step_threshold`, `add_team_members`, and `set_environment_variables` when it changes or removes a variable that exists. `set_scrub_list` saves at once.

## Steps

1. **Add the benchmark.** Ask for the repository (owner/name), the branch and a name. Call `add_benchmark` with `repo`, `ref` and `name`. The first call checks that the GitHub App can read the repository. TrainLoop then connects the benchmark. That can include paid AI work. The tests are imported by themselves when it is ready. `get_pipeline` shows the progress.
2. **Save the layout.** `set_repository_layout` says where eval PRs write tests in that repository: `tests_root` (the folder the repository keeps its tests in), `tests_subdir` (the folder under it for the tests TrainLoop writes) and, if the repository has one, `registry_path` (the benchmark's index file). **It is saved once and nobody can change it later.** Ask for each path, read the paths and the repository back, and wait for a clear yes.
3. **Save the client names.** Call `get_scrub_list`, then `set_scrub_list` with the names to remove from every eval PR. `terms` replaces the whole list, so send the full new list. An empty list is a valid answer: it says the team has no client names. Show the names to the user and put them nowhere else. Eval PRs and task generation wait for steps 2 and 3.
4. **Pick the model to score.** `get_scoring_choices` lists the models, `set_default_model` sets one. Nightly evals score this model.
5. **Set environment variables.** These are the plain settings the team's agent reads. Call `get_environment_variables` first, then `set_environment_variables` with `set` (name to value) and `remove` (names). Plain values only. Every saved value shows on the website. See below for secrets.
6. **Choose when steps start.** `get_pipeline` shows each step's `starts_at`, `unit` (what the number counts) and `default_starts_at`. `set_step_threshold` changes `starts_at`. A smaller number starts the step sooner and more often, which can cost more. 0 means the step never starts by itself. A start by hand still works.

## Secrets never go through chat

Never send a key, a token or a password through a tool. If the user wants to add or change one, do not ask for it. Tell them it can only be added on the website, and give them the link in `secrets_page` from `get_environment_variables`. That page shows the team picked in the browser, so name the team to pick there first (`team_name`). If they paste a secret into the chat anyway, do not save it. Tell them to replace it with a new one.

## Add people

`add_team_members` with the email addresses (up to 200) and the group, by its name on the Members page. Without a group they become Member. The first call changes nothing. It counts who would join and names who would move from another group. Show that to the user, and call again only after a yes, with `move` set to the people they agreed to move. The others stay in their group. A person with no account gets one, and shows as pending until they first sign in.

## At the end

List what is saved and what is still missing, in one short table. `get_pipeline` shows what still blocks each step.
