# Ermava beta

Ermava is a local tool that shows what AI coding work costs in a project and what of it looks avoidable. It reads the session files that Claude Code and Codex already keep on your computer.

This friends-only beta tests whether those figures are useful to you. Tell us where they look wrong.

**It does not promise a saving.** The figures are estimates at standard list prices in US dollars. Fast mode costs more, and Ermava does not detect it. Usage of models with no public price is left out of the amounts. On a subscription such as Claude Pro or Max, or ChatGPT, the amounts are not your bill: they show what the same usage would cost at API prices.

## Before you start

1. Download [ermava-cli-0.1.0-beta.3.tgz](https://github.com/Stellaria-Digital/ermava-beta/releases/download/v0.1.0-beta.3/ermava-cli-0.1.0-beta.3.tgz) from this repository's GitHub Releases and save it in your Downloads folder. Leave it packed. The beta is not on npm.
2. Open PowerShell on Windows, or Terminal on macOS or Linux. Run `node --version`. If the command is missing or the number is below `v22`, [install Node.js](https://nodejs.org/en/download) 22 or later, then open the terminal again.
3. Pick a Git project where you used Claude Code or Codex in the last 30 days. Type `cd "path to your project folder"` with its full path, and press Enter.

Windows and Linux are supported. macOS is best effort: the automated tests pass there, and one tester ran an earlier version.

By using Ermava you accept its [license](LICENSE). The [privacy page](privacy.md) says what it reads and keeps.

Ermava is made by Stellaria Games LLC. It is independent of Anthropic and OpenAI, and neither endorses it. Claude, Claude Code, Codex and ChatGPT are names of their products.

**On Windows, type `npm.cmd` instead of `npm` in every command on this page.** With npm 10.9.2 or older, PowerShell drops the `--` in these commands, and Ermava then misses options such as `--dry-run`.

If you saved the file somewhere else, replace `$HOME/Downloads` with that folder.

## 1. See your costs (about 5 minutes in the terminal)

```sh
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava doctor
```

npm may ask first whether it may install the file ("Ok to proceed?"). Answer `y`: this only puts Ermava in npm's cache. Ermava then names the folders it will read and asks again. Your sessions hold prompts and code, so answer no if you are unsure: then nothing is read. This command makes no report and changes no setting.

The first screen shows what each agent cost, what of it looks avoidable and up to three fixes. What Autopilot can do for you comes first, with the command that turns it on (step 3). When there is no fix to show, it gives the cost of what each conversation starts with, and one thing to try. That is a cost, not money you would save: part of it cannot be removed. When it says that single requests could not be checked, Ermava cannot tell whether there is anything to avoid.

Add `--all` to see every figure, such as the cost by model and effort level. The text on the screen can then show your branch names.

## 2. Make and share a report, if you choose

This step is optional. Run Doctor again with `--pdf`:

```sh
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava doctor --pdf
```

Ermava asks again before it reads your sessions. It then saves two files and prints the full path of each. They are in a folder named after your project, inside `ermava-reports` in your home folder (`~/ermava-reports`):

- `doctor-<day>.pdf`, a short report with charts.
- `doctor-<day>.json`, the same counts and a few more as data. See [an example made from invented sessions](examples/report.json) and [what each field means](report-format.md).

Both hold counts only, and never your branch names. Each run adds a pair, so you can compare them later. A second run on the same day adds `-2` to the names.

Nothing is sent by itself. Open both files, read them, and send **both** to [andre.vasquez@stellariagames.com](mailto:andre.vasquez@stellariagames.com) if you are happy with them. Send the files, not a screenshot. Please also answer:

1. What would you pay to know before you start a piece of work?
2. How much would you pay for it each month?

And tell us about any figure that looks wrong. That helps most.

## 3. Try Autopilot, if you choose

**Save one report before you turn it on** (step 2), so there is something to compare with.

It can change two things in this project:

- **Codex:** adds a line to each prompt that asks Codex to wait longer for running commands, instead of checking every second or so.
- **Claude Code:** changes how long the prompt cache is kept, only when your own last 30 days suggest that it would have cost at least 5% less.

See the changes first, then turn it on:

```sh
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava autopilot on --dry-run
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava autopilot on
```

`autopilot on` also keeps counts of your sessions in `~/.ermava/usage`, after asking to read them. Then it asks before it applies the changes.

Codex runs the new hook only after you trust the project and accept the hook under `/hooks`. Do not commit `.codex/hooks.json`: Ermava's entry holds a path on your computer.

Run Doctor again after your next Codex prompt. Its first screen says what is on and since when, and warns you if Codex has not run the hook.

**After at least seven full days, make a second report** with the command in step 2, and send both of its files if you choose to. It holds the day each setting was turned on and whether the hook ran. It does not say what Autopilot saved: your work differs from week to week.

## Undo everything

```sh
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava autopilot off
npm exec --offline --package "$HOME/Downloads/ermava-cli-0.1.0-beta.3.tgz" -- ermava history --delete
```

The first removes Ermava's settings and leaves yours. The second deletes the kept counts. Neither deletes your reports: delete `ermava-reports` in your home folder and the `.tgz` file by hand.

Small leftovers can remain: empty folders, `.ermava/state/.gitignore` in the project, and folders under `~/.ermava` in your home folder. If you use Ermava in no other project, you can delete `~/.ermava` too. npm also keeps copies of Ermava in its cache. To remove them, run `npm cache clean --force`, and delete the folder `_npx` under the path that `npm config get cache` prints. This empties the cache for everything, and npm downloads what it needs again.

## What the figures leave out

- **Some Git worktrees.** Run in the main folder, Doctor counts the sessions of the project's linked worktrees too. It cannot count a worktree outside that folder that Git no longer lists. Run inside a linked worktree, it shows that worktree only.
- **Other repositories inside yours.** Sessions that started there are left out, and Doctor says how many there were. Of a session that started in your project and moved, only the requests made in your project are counted.
- **Sessions opened in a folder above.** Doctor asks before it reads these whole, because they can hold your other projects. If you agree, it counts the requests that it can tie to this project, and says how many it could not. Otherwise it only says how many sessions there were.
- **Models with no public price.** Doctor says how many tokens have no price. With `--all` it names the models.
- **Work on a shared branch.** On `main`, `master`, `develop`, `dev`, `trunk` or your default branch, each session counts as its own piece of work.

## What is not tested yet

- How well the figures hold on other people's projects. So far they come mostly from Ermava's own, with one report from an outside tester.
- Whether Autopilot saves money in normal work. The waiting line was measured on one command in a few runs.
- Teams, and any agent other than Claude Code and Codex.

## Report a problem

Write to [andre.vasquez@stellariagames.com](mailto:andre.vasquez@stellariagames.com) with the command you ran, the message you saw, your operating system and `node --version`. Leave out code, prompts, branch names and secrets.
