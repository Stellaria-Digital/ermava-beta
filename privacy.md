# Ermava beta privacy

This page covers the report-collection beta (`0.1.0-beta.2`) and the `doctor --report` command in the [tester guide](README.md). Ermava makes no network requests, calls no external AI service, and sends no telemetry. The guide runs npm with `--offline` to use the beta file you already have.

## What Ermava reads

Ermava asks for permission before it reads the local session files saved by Claude Code and Codex. Those files can contain prompts, code, and tool output. Ermava uses details such as token counts, models, effort levels, and working folders to calculate costs. It also checks session content locally for patterns such as repeated content and large tool results.

- In the main project folder, the report can include linked Git worktrees, including ones in other folders. In a linked worktree, the report covers that worktree. The permission prompt shows up to 20 worktree paths and tells you how many there are.
- Codex keeps sessions for all projects together. Ermava reads the start of each file to find sessions for this project. It also reads the start of Claude Code sessions opened in a folder above the project to count those sessions.
- If there are sessions opened above your project, Ermava may ask separately to read them in full. Those files can include other projects. You can decline this read and still get your report. If you agree, Ermava counts the requests it can associate with this project.
- A session that moves between projects can be read in full. Ermava uses information such as working folders and request order to separate the work, and includes only the requests attributed to this project in the cost figures.

## What the report contains

The command in the guide creates a JSON file at the path you specify and leaves your project and agent settings alone. The file contains counts, estimated costs, and other summary figures. It also includes the report date, operating system family, Node.js major version, Ermava and agent versions, priced model names, and the state of any Ermava cost settings it can read. [Report fields and example](report-format.md)

The JSON omits prompts, source code, raw tool output, file names and paths, branch and repository names, and session or account identifiers. The separate text summary in your terminal can show branch names. If you choose to share, open the saved JSON first and send only the file and any feedback you want to add.

## If you email a report

- **Who receives it.** You send the file yourself to André Vasquez at [andre.vasquez@stellariagames.com](mailto:andre.vasquez@stellariagames.com). Your email identifies you to us.
- **How we use it.** For this beta, we review reports and accompanying feedback to check how well the estimates work across projects, investigate figures that look wrong, and see which parts of the report testers find useful.
- **What we keep private.** We don’t sell reports, publish individual submissions, or identify senders publicly.
- **How long we keep it.** We keep submitted reports and their emails for up to 12 months. To have yours deleted sooner, email André and ask us to delete both the report and the message it came in.

If your project belongs to an employer or client, share the report only if you’re allowed to share its usage and cost figures.

Stellaria Games LLC, Texas, United States. Last updated December 30, 2026.
