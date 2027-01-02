# Ermava beta: privacy

This page covers `0.1.0-beta.3` and the [tester guide](README.md).

**Ermava sends nothing.** The command has no network code. Your package manager, npm, may contact its own registry when it starts the command. The guide runs npm with `--offline`, to use the file you already have.

## What it reads

`ermava doctor` and `ermava autopilot` read the session files of Claude Code and Codex for the repository you are in and its linked Git worktrees, which can be in other folders. Those files hold your prompts, code and tool output. Ermava asks before it reads them, and the question names the worktrees, up to 20 of them, and says how many there are. Codex keeps the sessions of all repositories together, so the start of each file is read to find the right ones. The start of Claude Code sessions opened in a folder above the repository is read too, only to count them. A second question, or `--above`, lets Ermava read those sessions whole. They can hold your other projects. Ermava then uses the agent's folder and the files and folders that each request names to find the ones for this repository, and shows, keeps and reports nothing of the others. If a session of your repository also ran in another folder, its file is read whole, but of that other part only the folder, order, identifiers and token counts are used, and none of it is shown, kept or reported.

With `--yes` you agree in advance and it does not ask.

## What it keeps on your computer

| What | When | Where |
|---|---|---|
| Report with counts only | With `--report`, or beside the PDF | The file you name, or the folder in the next row |
| PDF and report file, both with counts only, a pair for each run. The folder is named after the repository, and the files after the day | Only with `--pdf` | `~/ermava-reports/<repository>-<id>/` |
| Counts for each model request, with its time, agent and version, model, effort level, branch name and hashed identifiers, and whether the session was complete, whether the request followed a prompt, and whether a check it reported passed. No prompt, code, path or tool output | With `autopilot on` or `autopilot status` once you agree to the read, or `doctor --keep` | `~/.ermava/usage` |
| An index of the repositories with kept counts. It holds a hash of each repository's path, not the path | Together with the counts | `~/.ermava/usage/index.json` |
| Autopilot's settings and hook, the day each was turned on, and whether Codex ran the hook | Only with `autopilot on` | The repository and `~/.ermava/autopilot` |

`ermava history --delete` deletes the kept counts of the repository you are in. Branch names stay on your computer: a report or PDF never holds them. It leaves the PDFs and the report files beside them: delete those you no longer want by hand.

## What Autopilot changes

`autopilot on` changes settings in the repository you are in, and shows each change before it asks. `--dry-run` shows them and writes nothing.

- **Codex:** adds a hook to `.codex/hooks.json`. It adds a line to each prompt that asks Codex to wait longer for running commands.
- **Claude Code:** sets how long the prompt cache is kept, in `.claude/settings.local.json`, only when your own last 30 days suggest that it would have cost at least 5% less.

`autopilot off` removes these settings and leaves yours. It keeps the counts and your PDFs and report files.

## What is in a report

Versions of Ermava, Node.js and your agents, your operating system family, model names, the day the report was written, how many days it covers, session counts, costs, what each model cost at each effort level, the amount for each cause, the cost of each agent with its causes and how much of it could not be checked, what large tool results cost, how much finished work cost and how predictable it was, what Claude Code's requests would have cost with each cache lifetime, which Ermava settings are on, the day each was turned on, and whether Codex has run Ermava's hook since. The [format](report-format.md) lists every field.

The PDF of `--pdf` shows a part of the same figures as text and charts, and its file properties hold only its title, Ermava's version and the day.

Neither holds prompts, code, tool output, file names, paths, branch or repository names, session identifiers, or anything that names you or your account.

## If you send us a report

You decide, and you send it yourself.

- **We will know it is yours.** The report names no one, but the message you send it in does.
- **What we use it for:** deciding what to build, published totals that name no one, and starting figures for people with little history of their own.
- **What we do not do:** sell it, or publish it with your name or your company's.
- **How long we keep it:** up to 12 months.
- **To have it deleted:** write to andre.vasquez@stellariagames.com. We delete the report and the message it came in. Totals already published stay.
- **Reports sent before this page changed:** for a report you sent before January 2, 2027, we keep to the uses named on the [earlier page](https://github.com/Stellaria-Digital/ermava-beta/blob/2bcda6e/privacy.md), unless you agree to these.

If your company has rules about sharing cost figures, check them before you send a report.

## Who we are

Stellaria Games LLC, Texas, United States, andre.vasquez@stellariagames.com. Last changed: 2027-01-02.
