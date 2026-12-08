# st-tasks — project notes

Maintainer notes for working on this tool. `README.md` covers setup and usage. This file covers the decisions, API quirks and conventions that the code doesn't explain on its own.

## What it is

- A CLI for checking (and, via a few write commands, updating) the OpenProject work packages assigned to the owner on https://projects.sourcetop.com (OpenProject user ID 26).
- One file, `st-tasks.js`. Plain Node ESM, **no dependencies**. Keep it that way: it uses `process.loadEnvFile`, global `fetch` and nothing from npm.
- Needs Node 22 or newer (`engines` in `package.json`). The dev machine runs Node 26.
- `npm link` installs three bin aliases for the same script: `st-tasks`, `st-task` and `st`. The symlinks go in `/opt/homebrew/bin`.

## Commands

| Command | Function | Notes |
| --- | --- | --- |
| `st` / `st-tasks` | `list()` | Open tasks assigned to me. Filters: `--all`/`-a`, `-p <project>`, `-s <status>`, `--json` |
| `st show <id>` | `show()` | Details, description, "Last updated", the last 5 comments |
| `st log [date]` | `worklog()` | Time logged on a date. Date: `today`, `yesterday`, `-N`, `YYYY-MM-DD`, in any position. `--text`, `--json`, `--miss` |
| `st week [range]` | `weekReport()` | Cross-tab of my time: project (or task with `--tasks`/`-t`) × day, totals right and bottom. `--json`, `--text` |
| `st log leaderboard [year\|date\|range]` | `leaderboard()` | Everyone's hours ranked: year to date by default, a year, a day (`today`, `-N`, `YYYY-MM-DD`) or a range (`a..b`, `a b`, either side optional). `--text` (`Name -> 1292.00 hours`, the format the team pastes), `--json`, `--fresh` (ignore the cache) |
| `st log <id> <dur> ["note"] [date] [--as act]` | `logTime()` | **Writes.** Creates a time entry |
| `st comment <id> "text"` | `comment()` | **Writes.** Prints `Comment #<n>`, the per-task number the web UI shows (position in the activities list) |
| `st start <id>` / `st close <id>` | `changeStatus()` | **Writes.** No user argument. `start --force` (`takeOver`) assigns the task to me |
| `st qa/question/at_client <id> [user]` | `changeStatus()` | **Writes.** Status, plus assignee when a user is given, or cleared with `-` (`opts.unassign` → `assignee: {href: null}`; also on `open`/`assign`) (optional, no picker on the command line; the `-i` menu still asks). Table in `STATUS_CMDS` |
| `st open <id> [user]` | `changeStatus()` | **Writes.** Status to Open from any status; assigns when a user is given (`--force` without one assigns to me, like `start --force`: `takeOver`). There is no browser-opening command any more: task IDs are OSC 8 links |
| `st assign <id> <user>` | `changeStatus()` | **Writes.** Assignee only (`to: null` in `STATUS_CMDS`), any status, no status check |
| `st -i` / `--interactive` | `interactive()` | Terminal only; no other command or option. Task `select()` → action menu (`interactiveTask()`) → back. Esc backs out one level, exits at the list |
| `st update` | `update()` | `git pull --ff-only` in the folder the script lives in (`ROOT`). No token needed, no arguments. Not a git clone → error |
| `st --help` | inline | Prints the comment block at the top of `st-tasks.js` (from line 2 to the first line that doesn't start with `//`), grouped into TASKS, TIME LOGGED, LEADERBOARD, WRITE, INTERACTIVE. **Keep it complete when you add a command or flag**, and keep the block unbroken: a blank line ends it. |

## Output (requested by the user, keep as is)

- **Always a table.** Bordered, rounded box drawing (`╭┬╮ │ ├┼┤ ╰┴╯`), dimmed borders, bold header.
- **List columns:** flag (NEW/UPD), ID, Project, Subject, Status, Priority, Last updated, Log. "Last updated" is the local `YYYY-MM-DD HH:MM` plus a dim relative time. "Log" is an OSC 8 link to `${BASE}/work_packages/<id>/time_entries/new` (plain text "+ Log" when not a TTY).
- **Log columns:** Time, ID, Project, Subject, Entries, Comments.
- **Missing log time (`st log --miss`):** shows only a table of tasks I commented on or changed the status of that day with no time entry ("N tasks with activity but no time logged DATE:"). Columns: ID, Project, Subject, Activity (`Commented`, `Status → X`), Log (`+ Log` link). `--json` adds `missingLogTime`; `--text` ignores the flag. It's a flag because it's slow (5-15s): `fetchTouched()` lists tasks with `updatedAt` `<>d` from the start of the local day **until now** (a task I commented on may have been updated since; all projects, any assignee), drops tasks that already have time logged that day, then reads each remaining task's `/activities` (12 at a time) and keeps mine. My activities per task are cached in `.cache.json` (`{base, meId, tasks: {id: {updatedAt, seen, mine: [{at, actions}]}}}`), valid while the task's `updatedAt` is unchanged, so repeat runs and other dates need few requests; entries unseen for 60 days are pruned. A corrupt or missing cache is ignored. A cold run for -14 takes ~40s, mostly because the collection query is ~2.5s per 100 tasks and `select` doesn't shrink it. Plain `st log` stays fast (one time-entries query). On a TTY the table is followed by a prompt to log time per task (see Write commands).
- **Week report (`st week`):** summary line ("You logged 29h 15m this week (Mon, 9 Nov 2026 → Sun, 15 Nov 2026) across N tasks in P projects (E entries, Xh per day over D days)"), then a cross-tab: rows are projects sorted by time (tasks with `--tasks`), columns are the days that have time logged, right-aligned, plus a right-hand `Total` column and a bold `Total` row. Empty cells are blank, like the web cost report. Days with nothing logged are dropped; above 14 of them the columns become weeks (`wk 02 Nov`), so a long range stays readable. The table needs ~100 columns and isn't truncated below that (only Subject/Comments shrink).
- **Leaderboard (`st log leaderboard [year | date | range]`):**
  - Summary line, then columns Rank (🥇🥈🥉 on a TTY), Name (mine bold with a green `◀ you`), Hours (2 decimals), an unnamed bar column (20 cells in eighths, scaled to the leader), Days (distinct days logged), Per day. A single day drops Days and Per day. Equal hours (to the minute) share a rank.
  - The summary line reads "Leaderboard 2026 · year to date (…)" in year mode, "Leaderboard · today (…)" for one day, or "Leaderboard · A → B" for a range, then "N people · Xh logged (entries visible to you)".
  - `parseBoardRange()` resolves the words, like `parseRange()` but: bare `-N` is **days** ago (one day), `YYYY` is a year (2000 to now), a missing left side of `..` is 1 Jan of this year. A start in the future is an error. `year` is set only in year mode (`--json` includes it only then).
  - `fetchTotals(from, to)` reads **all users'** time entries (no `user` filter; the token sees ~18 people). It starts with one `pageSize=1` count over the range: **≤500 entries is a single direct request (~2 s), no cache.**
  - Otherwise it works by whole month. Pages max out at 500 entries, at ~8.5 s each; `select` doesn't help, and **parallel requests are much slower** (4 at once took 61 s), so it fetches one page at a time. There is no `updated_at` filter on time entries.
  - Months are cached in `.leaderboard.json`: `{version: 2, base, months: {"YYYY-MM": {count, names: {href: name}, days: {"YYYY-MM-DD": {href: hours}}}}}`. Per-day data lets any sub-range be summed. A file with another `version` is ignored and rebuilt.
  - Every run count-checks the months the range touches (~0.35 s each), then re-reads the current month and months whose count changed, saving after each month. Cold 2026: ~3.5 min; warm: ~9 s. An hours edit that keeps a month's count is missed until `--fresh`.
  - `log leaderboard` is a sub-mode of `log` (`opts.board`, words in `opts.boardRange`, at most 2), recognised only as the first word after `log`. `--miss`/`--as` with it, or `--fresh` without it, are usage errors.
- The **Type**, **Due** and **Activity** columns were removed on purpose from the list and log tables (Activity only exists in the missing-log-time table). `dueLabel()` is still in the file but unused.
- **Summary line above the list:** "You have N open tasks: 7 Open, 3 In progress and 1 On hold." Statuses are sorted by count. Without `--all` it is followed by "Last checked … · N new or updated since then".
- **Log summary:** "You logged Xh Ym today (Wed, 14 Oct 2026) across N tasks (M entries)."
- **`log --text`** prints exactly this, for pasting into chat:
  ```
  Working on:

  - Task #20897: Subject
  - Task #20901: Subject
  ```
  When nothing is logged it prints "No time logged on DATE."
- **Clickable task IDs** use OSC 8 hyperlinks (`wpLink()`), pointing to `${BASE}/work_packages/<id>`. The user's terminal is Warp.

## Implementation notes

- **Colours and links** are on only when `process.stdout.isTTY && !process.env.NO_COLOR`.
- **`table()`**:
  - `strip()` removes both SGR and OSC 8 codes before measuring widths.
  - Width comes from `process.stdout.columns`, then `$COLUMNS`, then `Infinity`, so piped output is never truncated.
  - Only the Subject and Comments columns shrink (minimum 20).
  - `align: 'right'` on a column right-pads instead (the week report's day and total columns).
  - Columns with no title and no values are dropped.
- **`.state.json`** holds `{checkedAt, tasks: {id: updatedAt}}`. It drives the NEW/UPD flags. Only a plain, unfiltered open-task run writes it. `--all` shows no flags at all, otherwise closed tasks would all show as NEW.
- **`rel()`** returns m/h/d, then `Nmo ago`, then `X.Yy ago`. This keeps old tasks from showing duplicate-looking dates.
- **Update notice:** `updateNotice()` prints "Update available (N new commits). To update, run: st update" to **stderr** (TTY only, never with `--json`/`--text`/`--help`/`update`). It counts `HEAD..@{u}` locally, and a detached background `git fetch` runs when `.git/FETCH_HEAD` is over 6h old, so the notice shows one run after a push. Needs an upstream branch; silent otherwise.
- **Loader:** `loader` (spinner + progress bar) draws on **stderr** only when `process.stderr.isTTY`, otherwise every call is a no-op. Commands `start()` it before fetching and must `stop()` it before the first stdout line; `die()` stops it, and `exit`/`SIGINT` handlers restore the cursor. `fetchTouched()` drives the bar with `loader.progress(done, total)`. Test the TTY path with the Node wrapper (also set `process.stderr.isTTY = true`).
- **EPIPE** (e.g. `st | head`) is handled by a `process.stdout.on('error')` handler that exits 0.
- **Interactive widgets** (section marked `---- Interactive widgets ----` in `st-tasks.js`): zero-dependency, terminal only. `select()` is an arrow-key list with type-to-filter on raw stdin (`emitKeypressEvents` + `setRawMode`, Esc/Ctrl-C cancels (`q` is just a filter letter, so `qa`/`question`/names starting with q stay reachable), `Ctrl-P/N` move, `Ctrl-U` clears the filter, a `decorate` hook adds synthetic rows like "use task #N anyway"); its core (`selectState`/`selectKey`/`selectLines`/`filterItems`) is pure and testable by slicing the section out of the file. `input()` is a validated one-line prompt over `promptLine()`. Derived pickers: `taskPicker()`, `personPicker()`, `logWizard()`. The widget erases itself after a choice and echoes it on one line; the cursor is hidden while active and always restored.

- **Untrusted text:** subjects, comments, project and user names are written by other OpenProject users. Pass every API string through `cell()` (one line, for table cells and headers) or `safe()` / `decode()` (multi-line, for descriptions and comments) where it enters the program. They strip control characters and bidi overrides so content can't inject terminal escape sequences (fake OSC 8 links, OSC 52 clipboard writes).

- **Interactive mode (`st -i`):** `interactive()` sets `inSession`, which makes `die()` and `api()` throw instead of exiting (`api` keeps the `ambiguous` flag) and `cancel()` throw an error with `cancelled: true`, so any failed action prints one line and returns to the menu; cancelled wizards and pickers stay silent. The handlers carry no per-call soft flags. `changeStatus()` runs the person picker after its own status guard, as on the command line. After an ambiguous failure the menu re-reads the day's entries (log) or tells you to check the task before retrying. A failed refetch keeps the previous list with a warning. A status change returns to a refetched list. NEW/UPD flags stay relative to the check before the session, and the `.state.json` snapshot is written once at the start. `pickTask()` is the task list widget shared with `taskPicker()`. Test it by piping keystrokes (`\r`, `\033`, `\033[B`, with ~1s sleeps) into a Node wrapper that fakes `isTTY`/`setRawMode`, against a mock server.

## Write commands

- These are the only commands that change data on the live OpenProject. They run immediately, with no confirmation. Test them on a task the owner picks, and delete test time entries afterwards.
- **Time entries:** `POST /api/v3/time_entries` with `workPackage` and `activity` links, `hours` as ISO 8601 and `spentOn`. The server has no `/time_entries/form`, `/schema` or `/activities` list, so activity ids are hard-coded in `ACTIVITIES` (from the Log time form: 1 Project Management, 3 Developer, 29 Senior Developer, 19 QA, 30 Design / Wireframe, 6 Other). The default activity is the one on my latest time entry (`defaultActivity()`), else Developer (3).
- **Time entry `comment` is a plain string** on this server, both when reading and writing. Sending `{raw: ...}` stores the literal text `{"raw"=>"..."}`. Deleting needs `Accept: application/hal+json` (a bare `DELETE` gets 406); test entries are removed through the API with the entry's `delete` link.
- **Durations** mirror the Log time form: 0-8 h plus 0/15/30/45 min (`durationOf()`). The form's own values 25/50/75 for the minutes are hundredths of an hour, so we send real minutes.
- **Comments:** `POST /work_packages/<id>/activities` with `{comment: {raw}}`. The printed number and link anchor are the comment's 1-based position in the task's `/activities` list, re-fetched after the POST (that is the #N the web UI shows; the activity `version` is a journal counter that also counts non-comment changes, so it is wrong). If the re-fetch fails it falls back to the activity `id`.
- **Status:** `PATCH /work_packages/<id>` with `lockVersion` and `_links.status` (looked up by name in `/statuses`, not hard-coded). Assignees come from `<project>/available_assignees` (the work-package-level path 404s, paged by `fetchAssignees()`) and are matched by `matchName()`, or picked from a list when no user was typed.
- `api()` takes `{method, body}` for writes and `{soft: true}` to throw instead of exiting (used so `st log --miss` can carry on after one failure).
- `st log --miss` asks for a duration per task through `readline/promises` on a TTY only (`offerLogging()`).

## Argument parsing and error handling

- **Only the first word picks the command** (`parseArgs()`). Later words belong to that command and can never switch to another one: `st log 1 1h close 2` is a note, `st assign 5 John open` is a name. This matters because the commands write. To test the parser, slice `STATUS_CMDS` up to `fetchAssigned` (plus `parseDuration`) out of the file and run it with a stubbed `die`. Never test it through the CLI: a successful parse goes on to write.
- **Missing-argument completion** (terminal only): `parseArgs()` computes `canAsk` (stdin and stdout TTY) and, instead of a usage error, sets `opts.pickTask` (missing `<id>` on id-commands — `open` also shows closed tasks), `opts.askMessage` (`comment` without text), `opts.askLog` (`log <id>` without a duration) or `opts.askWho` (see below). After parsing, the dispatch fills these in with the pickers in the "Interactive widgets" section, then the normal handlers run unchanged: task picker → id, `logWizard()` → duration/date/note/activity, one-line `input()` → comment text. Without a TTY all of these stay strict usage errors, so scripts and pipes never prompt.
- **Missing `<user>`** (`assign` only; `user: 'required'` in `STATUS_CMDS`): on a TTY `parseArgs()` sets `opts.askWho` and `changeStatus()` runs `personPicker()` (arrow-key list of the project's `available_assignees` with type-to-filter) after the status guard, so a refused task never asks. The picked user goes straight into `opts.whoUser`, skipping `matchName()`. Cancelling dies without writing. Without a TTY it is the usage error.
- **Dates:** `parseDate()` round-trips `YYYY-MM-DD` through `fmtDate(dateOnly())`, because `Date` rolls impossible days over (`2026-02-30` → 2 March). It's the single check for every command, including `st log <id>` before it writes.
- **`st week`:** `parseRange()` takes the words after `week`. Bare `-N` is **weeks** back (`last`/`prev` = `-1`), a single date is the week containing it, two words or `a..b` (either side optional) is a day range parsed with `parseDate()`, where `-N` is days ago as everywhere else. Weeks start on Monday (`weekStart()`). Dashes other than `-N` are a usage error.
- `st log <id>`: after the duration and an optional date, the first other word starts the note and **everything after it is note**, including `-1` and `today`. `--` lets a note start with a dash.
- `api()` has a 30 s timeout. A thrown error carries `ambiguous` when a write may have been applied (timeout, dropped connection, 5xx; not refused/unresolvable). Writes add "check before trying again" to the message; `offerLogging()` re-reads the day's entries before offering a retry. Never retry a write blindly.
- After a successful write, follow-up reads must not fail the command: `logTime()` prints a warning if the day's total can't be fetched.
- `defaultActivity()` warns on stderr when it falls back to Developer because the lookup failed; no earlier entry falls back silently.
- `offerLogging()` guards every `rl.question()` (`ask()` returns null once the prompt is closed) and prints its summary in a `finally`, so Ctrl-C/Ctrl-D never lose the list of what was saved.
- The dispatch is wrapped in a try/catch that turns anything unexpected into a one-line error. `ST_DEBUG=1` prints the stack.
- **Testing failure paths:** run a copy of the script (the script keeps `.env`, `.state.json` and `.cache.json` next to itself) from the scratchpad against a throwaway local mock server, with `OPENPROJECT_URL`/`OPENPROJECT_TOKEN` set in the environment (they win over `.env`). A Node wrapper that sets `stdout.isTTY`/`stdin.isTTY` drives `--miss`; feed stdin slowly, because readline drops lines that arrive before a prompt. Use a normal port: Node refuses to connect to port 1.

## OpenProject API v3 quirks

- **Auth:** Basic auth with user `apikey` and the token as the password. Responses are HAL JSON.
- **Assigned open tasks:** `GET /api/v3/work_packages` with
  - `filters=[{"assignee":{"operator":"=","values":["me"]}},{"status":{"operator":"o","values":[]}}]`
  - `sortBy=[["updatedAt","desc"]]`
  - pagination via `pageSize` and `offset` (1-based page number)
- **Time entry ranges:** `spent_on` takes `<>d` with two plain `YYYY-MM-DD` values (no times), which is what `st week` uses; `fetchEntries()` takes an optional `to` and falls back to `=d` for one day. Entries carry the date in `spentOn`.
- **Time entries:** the `user` filter **rejects `"me"`**. Fetch `/api/v3/users/me` first and use the numeric ID. Filter the date with `spent_on` and operator `=d`. `hours` is an ISO 8601 duration such as `PT1H30M` (parsed by `hoursOf()`).
- **Activity / comment authors:** `_links.user` has no `title`, so names are looked up by href and cached (`userName()`).
- **Comments and descriptions** contain HTML entities. Pass them through `decode()`.

## Secrets

- The token lives in `.env` (`OPENPROJECT_URL`, `OPENPROJECT_TOKEN`), chmod 600, git-ignored. `.env.example` is the template.
- Never print, log, echo or commit the token. The original token was pasted into a chat on 2026-10-14, so it should be rotated at `/my/access_token`.

## Testing

- No test suite. Test by running against live data:
  ```sh
  env -u FORCE_COLOR NO_COLOR=1 COLUMNS=250 ./st-tasks.js
  env -u FORCE_COLOR NO_COLOR=1 COLUMNS=250 ./st-tasks.js log yesterday
  ./st-tasks.js log --text
  ./st-tasks.js | head -3          # EPIPE check
  ```
- `FORCE_COLOR` is set in Claude's shell and triggers a Node warning next to `NO_COLOR`, so unset it there. This doesn't affect the user.
- To test the TTY code path (colours, OSC 8, borders) without a real terminal, run the script through a small Node wrapper that sets `process.stdout.isTTY = true` and `process.stdout.columns`. `script` can't allocate a pty in the sandbox.

## Repo housekeeping

- Not a git repo yet. If it gets initialised, `.gitignore` already excludes `.env`, `.state.json`, `.cache.json`, `.leaderboard.json`, `node_modules/` and `/graft/`.
- `graft/` is a local code-graph cache (regenerate it with `graft build`). `.ignore` re-admits it to ripgrep search.
