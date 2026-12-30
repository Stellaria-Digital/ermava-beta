# Ermava beta: guide for testers

Ermava reads the session files that Claude Code and Codex already keep on your computer. It reports what your AI work in one repository cost, by model and effort level, and what of it looks avoidable. This beta tests whether those figures are useful to you.

**It does not promise a saving.** The figures are estimates at standard list prices. Fast mode costs more, and Ermava does not detect it. If you pay a flat subscription, they are not your bill.

By using Ermava you accept its [license](LICENSE). The [privacy page](privacy.md) says what it reads and keeps.

## You need

- Windows or Linux. macOS may work and is not tested.
- Node.js 22 or later (`node --version`).
- A Git repository that you worked on with Claude Code or Codex in the last 30 days.
- The file `ermava-cli-0.1.0-beta.2.tgz` that you were sent, saved outside that repository.

**Use only the file you were sent.** The beta is not on npm. If Ermava's own text suggests `npx @ermava/cli` or `npx @ermava/share`, do not run it: those packages are not published yet.

## 1. See your costs (about 5 minutes)

**On Windows, type `npm.cmd` instead of `npm` in every command on this page.** With npm 10.9.2 or older, PowerShell drops the `--` in these commands, and Ermava then misses options such as `--dry-run`.

Open a terminal in the repository. Replace the path with where you saved the file:

```sh
npm exec --package=/path/to/ermava-cli-0.1.0-beta.2.tgz -- ermava doctor --report ../ermava-report.json
```

npm asks first whether it may install the file ("Ok to proceed?"). Answer yes: this only puts Ermava in npm's cache. Ermava then names the folders it will read and asks again. Your sessions hold prompts and code, so answer no if you are unsure: then nothing is read. It installs nothing in your repository and changes no setting.

`--report` saves a file next to your repository with counts only, and prints all of it. Leave `--report ../ermava-report.json` out if you do not want the file. Doctor's other text on the screen can show your branch names, and the file never does.

**Do not run `ermava init`.** It installs a separate workflow that is not part of this beta.

## 2. Share the report, if you choose

Nothing is sent by itself. Open `ermava-report.json`, read it, and send it to andre.vasquez@stellariagames.com if you are happy with it. Send the file, not a screenshot. Please also answer:

1. What would you pay to know before you start a piece of work?
2. How much would you pay for it each month?

And tell us about any figure that looks wrong. That helps most.

## 3. Try Autopilot, if you choose

It can change two things in this repository:

- **Codex:** adds a line to each prompt that asks Codex to wait longer for running commands, instead of checking every second or so.
- **Claude Code:** changes how long the prompt cache is kept, only when your own last 30 days suggest that it would have cost at least 5% less.

See the changes first, then apply them:

```sh
npm exec --package=/path/to/ermava-cli-0.1.0-beta.2.tgz -- ermava autopilot on --dry-run
npm exec --package=/path/to/ermava-cli-0.1.0-beta.2.tgz -- ermava autopilot on
```

Codex runs the new hook only after you trust the project and accept the hook under `/hooks`. Do not commit `.codex/hooks.json`: Ermava's entry holds a path on your computer.

`autopilot on` also keeps the counts of your sessions in `~/.ermava/usage`, after asking to read them.

## Undo everything

```sh
npm exec --package=/path/to/ermava-cli-0.1.0-beta.2.tgz -- ermava autopilot off
npm exec --package=/path/to/ermava-cli-0.1.0-beta.2.tgz -- ermava history --delete
```

The first removes Ermava's settings and leaves yours. The second deletes the kept counts. Then delete the report and the `.tgz` file. Small leftovers can remain: empty folders, `.ermava/state/.gitignore` in the repository, and folders under `~/.ermava` in your home folder. If you use Ermava in no other repository, you can delete `~/.ermava` too. npm also keeps copies of Ermava in its cache. To remove them, run `npm cache clean --force`, and delete the folder `_npx` under the path that `npm config get cache` prints. This empties the cache for everything, and npm downloads what it needs again.

## What the figures leave out

- **Some Git worktrees.** Run in the main folder, Doctor counts the sessions of the repository's linked worktrees too. It cannot count a worktree outside that folder that Git no longer lists. Run inside a linked worktree, it shows that worktree only.
- **Other repositories inside yours.** Sessions that started there are left out, and Doctor says how many there were. Of a session that started in your repository and moved, only the requests made in your repository are counted.
- **Sessions opened in a folder above.** Doctor asks before it reads these whole, because they can hold your other projects. If you agree, it counts the requests that it can tie to this repository, and says how many it could not. Otherwise it only says how many sessions there were. Open the agent in the repository's own folder to have all its work counted.
- **Models with no public price.** Doctor names them and how many tokens they used.
- **Work on a shared branch.** On `main`, `master`, `develop`, `dev`, `trunk` or your default branch, each session counts as its own piece of work.

## What is not tested yet

- Results on other people's repositories. So far the figures come from one, Ermava's own.
- Whether Autopilot saves money in normal work. The waiting line was measured on one command in a few runs.
- Teams, macOS, and any agent other than Claude Code and Codex.

## Report a problem

Write to andre.vasquez@stellariagames.com with the command you ran, the message you saw, your operating system and `node --version`. Leave out code, prompts, branch names and secrets.
