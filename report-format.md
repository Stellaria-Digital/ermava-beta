# Counts-only report, `ermava.report/v0`

`ermava doctor --report <file>` writes this file. It holds amounts, counts, days, versions and names from fixed lists, so that a developer can read it and choose to send it. Ermava itself sends nothing. Validate a file with [report-v0.schema.json](report-v0.schema.json), and see an [example](examples/report.json).

This is a beta format, and it is not one of the supported v1 contracts. A later version can change any of it under a new `format` value. Until the first beta, `0.1.0-beta.1`, the format changed under this one: a report that an earlier build wrote has no `cost.efforts` or `waste.largeResults` and is refused. Write it again.

## Rules

- Every field is present. `null` means "not known" or "not enough data", as described below.
- A field that is not in the schema makes the file invalid. A reader refuses the whole file and does not ignore the field.
- No field holds free text. Each string is a day, a version, a model name or one of the listed values.
- Amounts are US dollars at Ermava's list prices, rounded to the cent. A developer's own price file cannot be used with `--report`. Shares run from 0 to 1.

## Fields

| Field | Meaning |
|---|---|
| `format` | `ermava.report/v0` |
| `setup.ermava` | Ermava's version, or `null` when it is not in the usual form |
| `setup.system`, `setup.node` | Operating system family (`windows`, `macos`, `linux`, `other`) and Node.js major version |
| `setup.agents` | Each agent found, with the latest 20 of its versions in the period |
| `setup.models` | Models that Ermava has a list price for. Any other model is left out by name and counts only in `cost.unpricedShare` |
| `setup.written` | The day the file was written, in UTC |
| `cost.days` | How many days back the report looks |
| `cost.sessions` | Sessions read, skipped, and read but incomplete. Sessions of linked worktrees are included. Skipped includes sessions that ran in another repository inside this one |
| `cost.total`, `cost.priceDate` | Cost of the period, and the date of the list prices |
| `cost.unpricedShare` | Share of all tokens that have no price, which no amount includes. `null` when there were no tokens |
| `cost.efforts` | Amount and number of requests for each model at each effort level the agent recorded, largest first, at most 30. `effort` is `null` when none was recorded or its name is not in the schema's list. A `count` of zero means the amount comes from session totals. Only models with a list price are named, and the amounts are part of `cost.total` |
| `waste.causes` | Amount and count for each avoidable cause, zero when none was found. They do not overlap |
| `waste.largeResults` | What tool results over 2,000 estimated tokens cost when they were sent and in each later request, with file reads apart from command and other output. It overlaps the causes, and the work can have needed them |
| `waste.longConversations` | The upper estimate for summarizing conversations at each size in tokens. It overlaps the causes |
| `waste.startInput`, `waste.workflow` | Input present from the start of each conversation, and requests that only touched workflow files. Neither is counted as avoidable |
| `work.items`, `work.finished` | All work items and the finished ones: how many, and the median and 90th percentile cost. Both costs are `null` below 10 priced items |
| `work.reworkShare` | Share of the cost of finished items that was spent on rework. `null` when finished items cost nothing |
| `work.scored`, `work.hitRate`, `work.rangeWidth` | Finished items scored for predictability, the share inside the expected range, and the high end of that range divided by its median. The last two are `null` below 10 scored items |
| `fixes` | What Autopilot has on: the waiting line, the cache lifetime it set (`null` when it set none) and the waiting line's hook failures in a row. The whole field is `null` when Autopilot's files cannot be read |

Work items can include kept records from before the period, as they do in the text report.

## What is not in it

Prompts, code, tool output, file names and paths, the names of branches and of the repository, session identifiers, and anything that names the developer or the account.
