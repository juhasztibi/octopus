<h1><img src="icon.png" alt="Octopus app icon" width="64" height="64" align="absmiddle"> Octopus</h1>

**Run a team of coding agents on your Mac, one task per tab, from issue to merged pull request.**

Octopus is a Mac app for Claude Code, Codex CLI, Gemini CLI or any terminal agent. Give it a GitHub issue, and it sets up a worktree for each repository and starts the agents. Then it keeps an eye on them, so you only step in when you are needed.

## Why you'll like it

- **Agents keep running.** A background service owns every agent's terminal. Close the window, and the work goes on.
- **Starts from GitHub.** Pick an issue or a pull request and get a task with its own branch and worktree.
- **Works across repositories.** A lead agent writes a plan, and one agent per repository builds its part.
- **Proves the work.** When an agent says it is done, your test command runs and a second agent reviews the commit.
- **Fixes its own pull requests.** Failing checks and review comments go back to the agent as a fix round.
- **Reviews for you.** One click starts an agent that leaves a pending review on a teammate's pull request. Nobody sees it until you submit it.
- **Tells you what needs you.** An overview and a menu bar count show which agents wait on you, and notifications let you reply.
- **Saves memory.** Idle agents are parked and woken with their conversation kept.

## Install

1. Download `Octopus-<version>.zip` from the [latest release](https://github.com/juhasztibi/octopus/releases/latest).
2. Unzip it and move `Octopus.app` to Applications.
3. Open it and click "Install the daemon".

After that, Octopus updates itself.

**You need:** macOS 26 or newer, `git`, the GitHub CLI `gh` logged in, and at least one agent program: Claude Code, Codex CLI or Gemini CLI.

---

`appcast.xml` is the update feed the app reads, at https://juhasztibi.github.io/octopus/appcast.xml.
