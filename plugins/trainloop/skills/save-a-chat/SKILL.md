---
name: save-a-chat
description: Save a whole TrainLoop Workbench chat as files on the user's computer, one zip with the main agent and every helper run in full. Use when the user gives a Workbench chat id (sesn_...) and says "download this chat", "save the trajectories", "export this chat as files", or wants the runs on disk to grade them with a script. Not for reading a few turns in the conversation.
---

# Save a chat

Get a Workbench chat as one zip, with one `.json` file per run: the main agent and every helper. Each run is whole. Nothing in the files is cut.

## Steps

1. **Get the chat id.** It starts with `sesn_`. If the user has only a title, ask for the id. If they are in several teams, ask which one and pass it as `team`.
2. **Pick the folder.** Save in the folder you are in, unless the user named another one. Go to that folder first. Do not change the `curl` line to do it.
3. **Call `download_trajectories`** with the chat id. It answers with the list of runs and one `curl` line.
4. **Run the `curl` line exactly as it is**, in the user's shell. Run it soon: the link works for 15 minutes. If it has expired, call the tool again. The files go straight to the user's disk. They never pass through you.
5. **Check the zip.** List its files and compare them with the runs in the answer. Tell the user the path and how many runs it holds.

## Keep the token private

The `curl` line holds a secret token in the `X-TrainLoop-Link-Token` header. Do not repeat the line in your answer, write it to a file, or move the token into the web address.

## Do not

- Open every file to retell it. The files are for the user or their script.
- Use this to read a few turns. `find_trajectories` and `view_trajectory` do that.
- Use this for a LangSmith run. It saves Workbench chats only.
