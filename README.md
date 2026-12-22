# TrainLoop skills

Skills that teach Claude Code and other AI agents the TrainLoop flows.

## Install

You need a TrainLoop account with **MCP access** in your team.

### Claude Code

```
claude plugin marketplace add TrainLoop/agent-skills
claude plugin install trainloop@trainloop
```

Then open Claude Code in the terminal, type `/mcp`, pick **plugin:trainloop:trainloop** and choose **Authenticate**. Your browser opens once.

### Codex

```
codex plugin marketplace add TrainLoop/agent-skills
codex
```

Type `/plugins`, pick **TrainLoop** and install it.

## Skills

| Skill | What it does | Try |
|---|---|---|
| `bad-run-to-test` | Turns a run that went wrong into an eval test, as a pull request | *Turn this bad run into a test* |
| `benchmark-loop` | Scores models, finds out why tests fail, asks for new tasks | *Score my default model on all tests* |
| `why-did-my-model-get-worse` | Compares two scoring runs and explains the tests that dropped. Only reads | *Why did my model get worse?* |
| `after-the-merge` | Follows merged tests to their scores, and says what they wait for | *I merged the PR, what happens now?* |
| `set-up-a-team` | Benchmark, layout, model, settings, people | *Set up my new team* |
| `save-a-chat` | Saves a Workbench chat as a zip of runs | *Download this chat* |

Just ask in plain words. The agent picks the skill. You can also call one by name in Claude Code, for example `/trainloop:bad-run-to-test`.

## What it connects to

One MCP server, `https://api.trainloop.ai/v1/mcp`. You sign in with your TrainLoop login. The package holds no keys and no scripts. An agent can do only what you may do on the platform, and it asks before it spends money. If you are in several teams, it asks which one to use.

If the sign-in does not work for you, use the MCP setup on your Docs page.

## Help

support@trainloop.ai

## License

MIT. See [LICENSE](./LICENSE).
