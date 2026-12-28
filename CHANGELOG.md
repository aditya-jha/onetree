# Changelog

## Unreleased

- Codex runs the hooks a repo ships in `.codex/hooks.json` only while the user
  has approved them, and otherwise skips them, mostly without a word: after a
  merge that changed a repo's command guard, sessions ran without it (#83).
  `onetree init --codex-hooks` (`codexHooks = true`) now refuses a Codex
  session's commands and edits there until the hooks run, with what to do about
  it. `onetree launch codex` does not start, and `onetree doctor` fails.

- The rules `onetree install` writes into each agent's instructions are 27%
  shorter (6,469 characters to 4,708). `onetree update` or `onetree install`
  puts the new text in place.

- "Rebase if the base moved" and "never force-push" could not both be followed
  once a branch was pushed (#30). The rules, `onetree snippet`, the
  session-start notice and `onetree sync` now say: rebase before the branch's
  first push, and merge the integration branch into it after that.

- The rules said "never touch other worktrees" but not how to continue another
  session's work. They now name the step, `onetree new <its slug>`, and keep a
  separate task in its own worktree.

- The rules no longer tell a scheduled job that a production checkout is
  read-only: the job does its work there as usual, and interactive sessions
  still only read.

- The rules against `git -C` now cover only commit, push, merge and rebase, not
  reading.

- The session-start message and `onetree snippet` said that `onetree info`
  prints the rules. It does not; they now name `onetree snippet`.

- PR states no longer read UNKNOWN for a private repo of your own while another
  `gh` account is active. With no `ghUser` set, onetree now asks as the repo's
  owner when that account is logged in, so gc removes its merged worktrees.

- `onetree doctor` no longer fails "scheduled gc covered all registered repos"
  after a good run, when the terminal's locale sorts the repo paths in another
  order than the scheduled job does.

## 1.4.0 (2026-12-22)

- In the Claude desktop app, a session that moved into a worktree with
  `change_directory` stayed in the sidebar as a project of its own after gc
  removed that worktree. A new Claude app session is now told about these
  sessions (idle for an hour, worktree removed by onetree over an hour ago) and
  archives them with the app's own archive tool, or asks first when the user
  has not given a standing OK.

- That list took in every Claude account on the Mac, though the app archives
  only the signed-in account's sessions: another account's leftover came back
  at each start as "not found". A session now hears only of its own account's,
  and each account's are cleared from a session in that account.

- gc kept a worktree forever as `after-merge` (commits after the merged PR
  head) when its PR had merged and the checkout was then synced with the
  integration branch, though every commit was already there. Such a worktree
  now goes as `in-integration` after the stale window, also when the pushed PR
  branch still exists on the remote. A commit of its own after the merge still
  keeps it.

- A repo registered inside a worktree, such as an agent's test fixture in a
  scratch folder, stayed in the registry after gc removed that worktree, and
  every later `gc --all` failed on it with `gc cannot inspect`. Removing a
  worktree now unregisters the repos inside it, and `onetree unregister <path>`
  drops an entry whose folder is already gone (it used to die with `no
  registered repo named`).

- GitHub Copilot in VS Code (and the Copilot CLI, which shares its runtime) is
  supported. When `~/.copilot` exists, `onetree install` writes
  `~/.copilot/hooks/onetree.json`, which runs the guard before each tool call
  and the session notice at the start of a chat, and puts the rules block in
  `~/.copilot/copilot-instructions.md`; `uninstall` removes both and `doctor`
  checks them. The hooks use Copilot's own format (`preToolUse`,
  `sessionStart`), and the guard refuses a Copilot call it cannot read.

- In a mirror with `onetree.lockIgnored` and no writable entries, the guard
  ended with exit 1 and no message, which Claude treats as a non-blocking error
  (the read-only files still refused the write), and the session notice was
  missing. It refuses with exit 2 again and the notice prints.

- `onetree init --guard` always creates `.eslintcache` and `.stylelintcache`
  empty in a locked root. It listed them while it was creating the earlier
  ones, so a cache next to tsc's build info was sometimes skipped and eslint
  then failed with EACCES.

- gc keeps an unguarded main checkout current: a registered one that sits clean
  on its integration branch is fast-forwarded like a guarded mirror, never
  switched; `git config onetree.follow false` opts out. `onetree new` and
  `onetree bootstrap` warn when main is behind, since settings, copied files
  and the bootstrap hook come from it. Park's fast-forward now passes
  `--no-squash`, so a `mergeOptions` setting cannot stage commits instead (#66).

- The dashboard is built with vite 8.3.8 and source-map-js 1.2.3, which clears
  the two high severity `npm audit` warnings shown during worktree bootstrap.
  Both are build tools; the served dashboard is unchanged in behaviour.

- Add `onetree install --gc-mode opportunistic` for macOS repositories in
  privacy-protected folders. Cleanup then runs, at most hourly, from eligible
  attended `onetree new` and `onetree launch` commands instead of launchd, so
  it inherits the interactive host's folder access. Runs are bounded, locked,
  resumable, host-attributed, and never fail the requested command (#61).
- GC now retains the checkout configured as `onetree.source`, and all mutating
  GC commands share one crash-recoverable machine lock.

- The shell wrappers load when `~/.zshrc` defines an alias named after an
  agent before sourcing them, such as `alias codex='codex --search'`. zsh
  expanded the alias inside `codex() {`, so the file stopped with a parse
  error and `codex`, `pi` and `dsh` started without onetree. The alias now
  calls the wrapper with its options. `onetree doctor` checks that the file
  loads when an alias names an agent, in place of its check for `dsh()`.

## 1.3.0 (2026-11-19)

- `onetree gc --all` reports inaccessible registrations, records scan
  coverage, and exits nonzero on an incomplete scan. On macOS, `doctor`
  checks the last scheduled run for freshness and coverage (#57).

- Worktree ownership keeps one row per session ID across restarts. The next
  owner registration compacts older duplicates. Only owners without a session
  ID are matched by process (#55).

- Session startup reports when a task worktree is behind its integration
  branch. Run onetree sync for incoming paths and a safe fast-forward.
  Behind notices and sync results appear in onetree events (#53).

- An agent session can no longer change another session's worktree. The
  sessions that made or asked for a worktree (`onetree new`, `carry`,
  `launch`) are recorded as its owners; for any other session the guard
  treats it like a guarded main (reading passes, writes are refused with how
  to make its own worktree), and the session-start hint says so when a session
  opens there, as the Claude app's **+** does after a session moved into a
  worktree. A fork or side chat continuing the work runs `onetree new <slug>`
  to join. gc records owners for existing worktrees from their `new` events.

- `onetree new` and `onetree bootstrap` copy the gitignored files a repo's
  `.worktreeinclude` matches (`.gitignore` syntax), the file Claude Code copies
  from, so a repo keeps one list instead of repeating it in `onetree.copy`. With a `.worktreeinclude`, `copy`'s `.env .env.local` default
  no longer applies; entries you set still do. `onetree info` shows it on the
  `copy` line.
- The guard no longer refuses a read-only `awk` whose program compares with
  `>` (`awk '$1>2 && $1<3'` was taken for a redirect into a file `2`). An awk
  program is now judged as awk: `print > file`, a `|` pipe and `system()` are
  refused in a guarded checkout.

## 1.2.0 (2026-11-18)

- `onetree park` (and so `gc` and `update`) fast-forwards a guarded main on its
  integration branch that holds untracked files, such as an IDE's `.idea/`. It
  used to call them uncommitted changes and leave main behind, so a guarded
  onetree source with one never updated (#40). Switching a main back to its
  integration branch still waits for a clean checkout.

- pi: when the worktree a session made is gone (gc removed it after its PR
  merged), the next bash, write or edit call is refused with a reason naming
  it, instead of quietly running in the folder the session started in. A
  resumed or forked pi-nexus session did that in an unguarded main checkout on
  2026-11-16 (#43). Later calls run in that folder, judged by the guard as
  usual.
- `onetree install` (and so `update`) on macOS waits until launchd has let go
  of the old gc job before loading the new one, and retries the load. On
  2026-11-14 the load right after the unload failed with `Bootstrap failed: 5:
  Input/output error`, and the hourly gc job stayed unloaded with nothing
  saying so (#41). If the job still won't load, install now says it is NOT
  loaded, prints the command that loads it, and exits non-zero.
- `onetree update` refuses a contributor clone with uncommitted changes to
  tracked files, naming them, instead of installing them. It used to pull and
  install whatever the checkout held: on 2026-11-14 that was another session's
  unfinished `bin/onetree` (#32). A guarded clone is now parked (unlocked,
  fast-forwarded, locked again), since `git pull` cannot write its locked
  files, so onetree's own checkout can be guarded and still deploy.

- dsh: a session can make another worktree of its repository. The dsh plugin
  registers an `onetree_new` tool that runs `onetree new` outside dsh's
  sandbox, bound to the session, and opens the worktree in the session's
  sandbox; the session keeps its working directory and works there through
  `workdir`. The plugin also opens a worktree of the session's repository
  that a call names, and gc keeps every worktree a loaded session opened.
  Refusals, the session hint and the rules point dsh at the tool and at
  `workdir`, not `cd` (#24).
- `onetree new` tries each place it writes before git does anything (the
  main's git directory, the worktree's folder, the global config when it must
  change) and names the one it cannot write. It no longer rewrites the global
  config on every run: a sandboxed agent cannot write it, so `new` failed with
  `could not lock config file` (#24).
- dsh: gc's session records are written one at a time under a lock: two
  writes started together (a worktree opened as the working directory moved)
  could drop one's fields. Recording a session no longer clears its archived
  mark.

- `onetree gc` keeps a worktree a dsh session works in. dsh runs every session
  in one server process outside the worktree, so gc never saw one and could
  remove the worktree under an open session after the stale window. The dsh
  plugin now records where each session works; gc keeps the worktree while dsh
  holds that session's `session.lock` open (it does while the session is
  loaded) and the session is not archived (#35).

- `onetree gc` no longer removes a fresh worktree as merged. A worktree with
  no commits of its own sits on a `main` commit, and every PR cut from `main`
  later contains it, so gc read it as "inside a merged PR" and removed it
  within the hour instead of after the stale window: a dsh session left open
  lost its worktree and was put back in the read-only main checkout.

- `onetree guard`, which runs before every agent tool call, reads the list of
  guarded checkouts once instead of up to three times: about 77 ms a call instead of 108 ms
  on macOS, where each git start goes through the xcrun shim (#28).

- dsh: a new session shows at once in a guarded repo. The plugin made its
  worktree before returning from dsh's session announcement, so "New Session"
  hung for the 10–20 s that takes and looked like nothing happened (a second
  click made a second worktree). The worktree is now made in the background
  and the session's first tool call waits for it.

- `onetree auto` takes the next free name (`<agent>-<time>-2`, `-3`, …) when the
  worktree folder or branch of that second is taken. Two sessions started in
  the same second were handed one worktree, because `onetree new` returns a
  folder that exists as it is; three dsh sessions made in one second on the
  Linux CI runner showed it (#20). The name is checked, not locked.

- `onetree new` and `carry` record the new worktree as trusted in
  `~/.claude.json` when Claude already trusts its main checkout. The Claude
  desktop app asked for workspace trust on every `change_directory` into a
  worktree, and after five minutes without an answer the move failed with
  "Couldn't move the session to …": a session that ended its turn while a
  background agent worked never moved. A `review` checkout is not recorded.

- A dsh session started in the browser on a guarded main checkout gets its
  worktree with no step by the user or the agent. Nothing made one (the web UI
  picks the session's folder, so the shell wrapper never ran), the first script
  was refused, and the agent could not follow the refusal: dsh's sandbox
  stopped `onetree new` at `~/.config/onetree/config: Operation not permitted`
  (#20). The dsh plugin now follows the session's working directory. When dsh
  announces a session with it in a guarded main checkout, the plugin runs
  `onetree auto dsh` there (the wrapper's command, unchanged: the worktree is
  `dsh-<timestamp>`), opens the worktree and its git folders in the session's
  sandbox, moves the working directory there and tells the session once. A
  session already in a worktree (a resume, a fork, a subagent) only has it
  opened; before each tool call the plugin opens the worktree the working
  directory is in, if that is not done yet, and the guard judges the call in
  that directory. A session is moved only after every grant is made; if one
  cannot be, it is told why and the next call tries again. `onetree
  codex-grants` now exits non-zero when a folder it must list cannot be
  prepared (it used to skip it and exit 0). The plugin's session hint had
  never been shown: it listened to `agent/session-start`, which dsh does not
  emit (the event is `agent/created`). The hint and a refusal now say "this
  session works in <worktree>" when the working directory is in one, and no
  longer that a dsh session cannot change its folder. The web UI still lists
  the session under the folder it was created in. Run `onetree update` to
  rewrite the plugin.
- A sandboxed dsh can commit in its worktree. dsh's `workspace-write` sandbox
  (the headless default) kept the worktree's git directory read-only, so
  `git commit` failed on `index.lock`; onetree granted those folders to Codex
  at launch and to dsh not at all. The dsh plugin now grants a session in a
  worktree what `onetree codex-grants` lists, through dsh's own per-session
  grant, for every profile. `codex-grants` prints nothing for a main checkout
  (it used to list `.git` itself). Run `onetree update` to rewrite the plugin.
- dsh started as `pnpm dsh web` (`node … apps/cli/src/bin.ts`, a relative path
  with no "dsh" in it) still got the generic next step in a refusal. The guard
  now takes the agent from what the dsh plugin (or the pi extension) sends, and
  `onetree new` run from a dsh shell command knows dsh by the `DSH_SESSION_ID`
  dsh sets. The same id binds the new worktree to the dsh session, so a later
  refusal says "this session already has a worktree" and names it.
- dsh run from its source checkout (`node … deepseek-harness/apps/cli/src/bin.ts`,
  what `pnpm dsh` and a wrapper around it start) is recognised as dsh, so
  `onetree new` and the guard give it dsh's next step (`workdir`) where it got
  the generic one, or Claude's when started from a Claude shell.

- Claude CLI, IDE and SDK sessions are no longer told to call `EnterWorktree`
  after `onetree new`; like every other agent they prefix commands with
  `cd <worktree> &&` and edit by absolute path, and the rules say never to
  call it. `EnterWorktree` binds the session to that worktree, and Claude Code
  then refuses any shell command with git in it that it cannot verify (a
  `$(…)`, a loop, a variable), in the session and all its subagents: one
  session took 153 refusals after a single call (#15). Run `onetree update`
  to refresh the rules block in `~/.claude/CLAUDE.md`.
- The guard judges an interpreter by the script it runs, not by every
  argument. `python3 tools/x.py --repo <main checkout>`, run from a worktree,
  was refused as "running a mirror script by path" although the path was data;
  and `python3 -u <main>/x.py`, `node --inspect server.js` in a main checkout
  and `npm --prefix=<main> run build` passed, because an option came first.
  Now the script is the first word that is no option, `npm` is judged by its
  subcommand and `--prefix`, and `python3.12` counts as python (#15).
- `onetree new` in a session that cannot write the main checkout's `.git` (a
  Codex under `workspace-write`, whose sandbox is fixed at launch) says so and
  names `onetree launch --task <slug> <agent>`, where it used to die on git's
  "could not lock config file".

## 1.1.0 (2026-11-12)

Install without cloning, and updates that follow releases instead of `main`.

- `install.sh`: `curl -fsSL https://raw.githubusercontent.com/aditya-jha/onetree/main/install.sh | bash`
  clones the newest release into `${ONETREE_HOME:-~/.local/share/onetree}` and
  runs `onetree install`; rerunning it updates in place. It refuses a folder that
  holds anything but an onetree checkout.
- `onetree update` follows releases: a release install moves to the newest
  `vX.Y.Z` tag, a contributor clone still fast-forwards its branch, and a
  Homebrew install prints the `brew upgrade` command instead of changing anything.
  On 1.0.0, a release install's `update` still pulls `main` and fails: rerun
  `install.sh` once to reach 1.1.0.
- `onetree version` adds `(dev <short sha>)` when run from a clone that is not at
  a release tag.
- Docs: the README installs with `install.sh` first and the clone second, with
  one update line for each. `RELEASING.md` is the release procedure, written
  as commands with a check after each. `AGENTS.md` (loaded by `CLAUDE.md`) holds
  the rules for changes, and `CONTRIBUTING.md` points to it.

## 1.0.0 (2026-11-12)

First public release: guarded main checkouts, one-command worktrees with
dependencies in place, PR-aware hourly cleanup, and hooks for Claude Code,
Codex, pi and dsh. See [README.md](README.md) for what each part does.
