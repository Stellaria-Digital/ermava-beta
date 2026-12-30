# Ermava beta

Ermava is a local tool that helps you see what AI coding work costs in a project and where some of that cost might be avoidable. It reads the session files Claude Code and Codex already keep on your computer. The report covers the last 30 days and breaks down estimated costs by model and, when recorded, effort level.

This friends-only beta is for collecting reports. We want to find out whether the figures match what you see in your own projects, which parts are useful, and where the estimates are off.

The figures use standard list prices in US dollars. Your subscription or actual bill may differ. Ermava can’t detect fast mode, and the estimate leaves out usage it can’t price.

## 1. Get ready

1. Download [ermava-cli-0.1.0-beta.2.tgz](https://github.com/Stellaria-Digital/ermava-beta/releases/download/v0.1.0-beta.2/ermava-cli-0.1.0-beta.2.tgz) from this repository’s GitHub Releases and save it in your Downloads folder. Leave it packed.
2. Open PowerShell on Windows or Terminal on macOS or Linux. Run `node --version`. If the command is missing or the number is below `v22`, install Node.js 22 or newer, which includes npm, then reopen your terminal. [Download Node.js](https://nodejs.org/en/download)
3. Pick one of your own Git projects where you used Claude Code or Codex in the past 30 days. In your terminal, type `cd "path to your project folder"`, replacing the text inside the quotes with the full path to the top-level folder of that project. Press Enter.

The beta package has been exercised on Windows and Ubuntu under WSL2. The macOS steps are best effort and have yet to be tested. [Beta license](LICENSE)

## 2. Run Ermava from your project folder

Run the command for your operating system in the same terminal, while it’s open in your project folder. Ermava uses that folder to decide which project to report on.

**Windows (PowerShell)**

```powershell
npm.cmd exec --offline --package "$env:USERPROFILE/Downloads/ermava-cli-0.1.0-beta.2.tgz" -- ermava doctor --report "$env:USERPROFILE/Downloads/ermava-report.json"
```

**macOS and Linux (Terminal)**

```sh
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.2.tgz" -- ermava doctor --report "$HOME/Downloads/ermava-report.json"
```

If your Downloads folder is in a different location, replace both paths with the full paths you want to use. The folder for the report must already exist.

1. If npm asks `Ok to proceed?`, type `y` and press Enter. This lets npm run the beta from its local cache.
2. Ermava lists the folders it wants to read. Review them, then type `y` and press Enter if you agree. Press Enter without typing `y` to decline. If Ermava asks about sessions opened one or more folders above your project, you can skip those and still get a report for the project.
3. Look for `Report written to` in the terminal. Open `ermava-report.json` in Downloads to review it. The beta.2 terminal output also shows a sharing command. To share your report, follow the email instructions below.

## 3. Email your report if you choose

Attach `ermava-report.json` and email it to **[andre.vasquez@stellariagames.com](mailto:andre.vasquez@stellariagames.com)**. A sentence about what looked right, what surprised you, or which figure seemed wrong is plenty. If the command failed, email your operating system, the result of `node --version`, and the error text after removing private details.

## Privacy

- **What Ermava reads.** With your permission, it reads local Claude Code and Codex session files, which can contain prompts, code and tool output. It checks where sessions were opened to decide which work belongs to the project. It uses session details such as model and token counts to calculate estimates.
- **What goes in the report.** The JSON file contains summary figures, model names, and version information. It omits prompts, code, raw tool output, file paths, branch and repository names, and account or session identifiers. The terminal summary can show branch names, so share the JSON file instead of a screenshot or terminal transcript.
- **What stays on your computer.** This command leaves your project files and agent settings alone. Ermava makes no network requests, uses no external AI service to make the report, and sends no telemetry. The report stays local until you send it.
- **How we use submissions.** André uses emailed reports to check the estimates, investigate discrepancies, and understand which breakdowns are useful. The email identifies you. We don’t sell or publish individual reports. You can request deletion by emailing André. [Full privacy details](privacy.md)

[View an example report from synthetic data](examples/report.json) · [See the report fields](report-format.md)
