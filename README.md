# Computer

A computer is the small set of hands an agent gets, not a full desktop. Each agent gets its own copy, so its logins and files stay separate from every other agent's.

## What an agent can do

- Open pages, read them, click, type, and take a screenshot in its own browser.
- Read, list, and write files in its own workspace folder.
- Run a shell command in that same folder.
- Hand the browser to a person, who can look at it and type without that input going back to the agent.

## What an agent can reach

- Its own browser profile, including sites it has signed into.
- Its workspace folder. File tools accept only paths inside that folder. Absolute paths, `..`, and symlinks that leave the folder are refused.
- A shell whose working directory and home are that workspace. The shell does not inherit the computer process's environment, so it cannot print the deployment's secrets. Output is capped, and a command cannot run forever.
- The network, through the browser and through those shell commands.

A shell can reach whatever its container can reach. That is why each agent gets its own computer. The supervisor only starts, stops, and resets those copies. It does not add abilities, and it is the only program that holds the Docker socket.

## What is in this repo

| Directory | What it holds |
| --- | --- |
| `agent-computer` | Browser, files, and shell for one agent. Chromium is its child process. |
| `supervisor` | The Docker socket. Start, list, stop, and reset of computers. |

This is CopilotKit [OpenBot](https://github.com/CopilotKit/OpenBot) at `b6932d31`, under the MIT license in `LICENSE`.
