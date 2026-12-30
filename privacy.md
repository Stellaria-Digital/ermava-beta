# Ermava beta: privacy

**Ermava sends nothing.** The command has no network code. Your package manager, npm, may contact its own registry when it starts the command.

## What it reads

`ermava doctor` and `ermava autopilot` read the session files of Claude Code and Codex for the repository you are in and its linked Git worktrees, which can be in other folders. Those files hold your prompts, code and tool output. Ermava asks before it reads them, and the question names the worktrees, up to 20 of them, and says how many there are. Codex keeps the sessions of all repositories together, so the start of each file is read to find the right ones. The start of Claude Code sessions opened in a folder above the repository is read too, only to count them. A second question, or `--above`, lets Ermava read those sessions whole. They can hold your other projects. Ermava then uses the agent's folder and the files and folders that each request names to find the ones for this repository, and shows, keeps and reports nothing of the others. If a session of your repository also ran in another folder, its file is read whole, but of that other part only the folder, order, identifiers and token counts are used, and none of it is shown, kept or reported.

With `--yes` you agree in advance and it does not ask.

## What it keeps on your computer

| What | When | Where |
|---|---|---|
| Report with counts only | Only with `--report` | The file you name |
| Counts for each model request, with its time, agent and version, model, effort level, branch name and hashed identifiers, and whether the session was complete, whether the request followed a prompt, and whether a check it reported passed. No prompt, code, path or tool output | With `autopilot on` or `autopilot status` once you agree to the read, or `doctor --keep` | `~/.ermava/usage` |
| An index of the repositories with kept counts. It holds a hash of each repository's path, not the path | Together with the counts | `~/.ermava/usage/index.json` |
| Autopilot's settings and hook | Only with `autopilot on` | The repository and `~/.ermava/autopilot` |

`ermava history --delete` deletes the kept counts of the repository you are in. Branch names stay on your computer: a report never holds them.

## What is in a report

Versions of Ermava, Node.js and your agents, your operating system family, model names, the day the report was written, how many days it covers, session counts, costs, what each model cost at each effort level, the amount for each cause, what large tool results cost, how much finished work cost and how predictable it was, and which Ermava settings are on. The [format](report-format.md) lists every field.

It does not hold prompts, code, tool output, file names, paths, branch or repository names, session identifiers, or anything that names you or your account.

## If you send us a report

You decide, and you send it yourself.

- **We will know it is yours.** The report names no one, but the message you send it in does.
- **What we use it for:** deciding what to build, published totals that name no one, and starting figures for people with little history of their own.
- **What we do not do:** sell it, or publish it with your name or your company's.
- **How long we keep it:** up to 12 months.
- **To have it deleted:** write to andre.vasquez@stellariagames.com. We delete the report and the message it came in. Totals already published stay.

If your company has rules about sharing cost figures, check them before you send a report.

## Who we are

Stellaria Games LLC, Texas, United States, andre.vasquez@stellariagames.com. Last changed: 2026-12-29.
