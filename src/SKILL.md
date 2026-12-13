# herdr-app: drive the person's window

Windows Custom builds default to `~/.config/herdr-custom` instead of `~/.config/herdr-app`. HERDR_APP_HOME still takes priority.

Herdr shows spaces, tabs and panes. herdr-core (`hc`) runs their terminals
and keeps them alive when the window closes. Use `herdr-app` only to change
what the person sees. For starting, reading, messaging, waiting on or cleaning
up agents and programs, read `hc --skill` and use hc.
Your terminal address is `$HC_TERMINAL_ID`; it is not a pane ID.

## Inspect before acting

```sh
herdr-app ls          # spaces > tabs > terminals, including pane IDs
herdr-app status      # current layout, focus, overlays, zoom and file/mod errors
herdr-app commands    # available commands, arguments and descriptions
```

`ls` and `status` talk to the running window, not a new app. `commands`
prints the built-in command list even without an open window. Do not launch bare
`herdr-app` to inspect it: that opens or raises the window. Do not stop,
signal or restart the person's app or core. A window closing does not kill
its terminals.

`app.check_updates` checks for newer releases. Settings reports "Up to date"
only after a successful check; on failure, check the connection and retry.
Custom macOS releases from `0.1.13.7` check this fork's GitHub Releases (including
`custom-v` previews), download and verify the update, then offer `app.update`
to restart the app. They leave the shared core running; a core update is a
separate action. Install the app into a writable Applications folder first.
Older custom DMGs require one manual upgrade to acquire this updater.
Custom tabs keep a fixed width (default 220px) while their label follows the focused panel.
Settings → Look → Tab width adjusts it from 160 to 400 px; Reset restores 220 px.
This mod preference persists in `shared.json` as `tabs.width` and applies immediately.
Files opens files and folders from its address bar (Enter / 打开) on the current machine, accepting
absolute, home (`~`/`~/…`) and root-relative paths. Manual browsing pins its root
per machine/workspace until 跟随终端 restores terminal following. Right-click
a file or folder to copy its relative or absolute filesystem path to the local clipboard;
relative paths start at the current Files root, including on SSH machines.
The same menu offers 下载…: choose a local directory (Downloads by default),
then start a binary-preserving download or a `.tar.gz` folder archive. Existing
destinations are never overwritten. The progress window may be closed while
the transfer continues. Python 3 is needed on the app host and source machine.
Remote data uses SFTP on the machine's configured SSH target; Core still prepares
metadata/archives and verifies the source. The dialog shows the transport and
offers 兼容模式 before starting. Missing SFTP, custom `--via` routes or unsupported
paths use Core with a visible reason. SFTP failures do not silently retry via Core.
The bottom-right 下载 float keeps progress visible after details close. Click a
task to reopen its existing job, 收起/展开 to compact the list, or × to dismiss a
finished result. Recent completed/failed results remain for 24 hours (up to 20).
The header × hides the whole float without cancelling. Files → 下载 opens the
task list again; 清除已结束 removes finished results only. New downloads show
the float again, and the history window can be closed independently.
Shipped layouts include `{mod:"file-download", props:{role:"progress"}}` as a
root floating block at `edge:"bottom", align:"end"`; add it to personal layouts
to enable the same view there. No active worker is cancelled by these controls.
Files can open a selected file as a panel or a new tab. The `file-panel` mod
uses `{path, on, title, folder}` props to pin its file and machine; it does not
follow terminal focus or write the file. Markdown has Preview / Source modes.
Move a file panel by its top-center grip, including between tabs within the
same workspace. Moves retain the panel id, props and terminal processes.
Cmd-click on macOS or Ctrl-click elsewhere opens a path in terminal or agent
output. Directories open in the right Files panel and files open in read-only
tabs. Paths resolve on the source terminal's machine and relative paths use
its working directory. Web links open in the system browser.
When a link includes a location (`file.rs:42`, `file.rs:42:7`,
`file.rs:42-50` or `file.rs#L42-L50`), the tab opens in source view at
that position or at the first line of the range.
Traex labels in Agents, tabs and pane headers resolve the process's own saved
session name with a read-only probe on its machine; they refresh about every
five seconds and fall back to its terminal title when metadata is unavailable.
Antigravity CLI labels use the same refresh and resolve saved conversation
titles through each foreground `agy` process's open presence lock.
Claude Agent View background sessions use a read-only `claude agents --json --all`
fallback on Linux, through their foreground process's own binary and profile.
The terminal's current title must match one session name exactly; duplicate or
unmatched names keep Status unknown. Agents, tab rollups and pane headers refresh
about every five seconds. A Claude Agent View dashboard shows the profile-wide
working/needs-input summary as Claude Dashboard, with its scope in the tooltip;
it is not treated as one attached session. This display fallback does not modify native core
status or notifications, inject input, install hooks or restart any process.
For a native `N shell(s) still running` working report, the display additionally
matches the interactive session by PID and verifies its completed transcript turn.
Agents, tabs and pane headers show Done/Idle with the background-shell count in
the tooltip. A new prompt/API request or an uncertain/missing proof keeps the
native status. Background commands continue running.

## Show something when asked

New spaces and tabs are shown immediately: only create them when asked.
Pick an explicit, useful name for every new space and tab; don't rely on
default names. Use IDs from `ls` rather than guessing or acting on the wrong
focused pane.

```sh
herdr-app do space.new --name api --folder /path/to/api
herdr-app do tab.new --name "fix login" --argv '["claude"]' --task "Look at the login bug"
herdr-app do pane.split --direction right --pane p12
herdr-app do agent.focus --terminal t7
```

For a remote space:

```sh
herdr-app do space.new --name "remote api" --machine vps --folder /srv/api
```

The folder is on that machine; tabs and splits in the space stay there.
New-space keys and clicks follow the focused space's machine. Script commands
without `--machine` still use this computer; `--machine ''` explicitly chooses it.
The agent menu checks and starts agents in the remote Unix user's
login/interactive shell (sh, bash, zsh, dash, ksh or fish), including its
configured PATH. Other shells keep the sh launcher.
`terminal.open --folder /path --place down` starts the split in that folder,
including when `--argv` supplies a program. Without `--folder`, it follows the
focused terminal's folder. If an inherited local folder was deleted, new spaces,
tabs and splits retry in that machine's home. An explicit invalid folder
still fails.
`hc machine ls` lists machines. Use `hc run --on vps ...`, `hc exec --on vps ...`
and `hc file ... --on vps ...` for remote work, not your local file tools.

`do` accepts `--key value` arguments (JSON for arrays/objects) or one JSON
object. Unknown argument names fail and list valid names. Target IDs (`id`,
`pane`, `space`, `target`, `terminal`) must be strings; other non-null types fail before
the current-target default can apply. Null keeps its omitted-argument meaning.
Use `commands` to confirm the command's exact shape:

```sh
herdr-app do pane.split '{"direction":"right","pane":"p12"}'
```

`pane.swap {pane?, direction | target}` trades the places of `pane` (default:
the focused one) and its neighbor in a direction, or `target`, another pane of
the same tab. Give `direction` or `target`, not both. Focus stays with the same pane:

```sh
herdr-app do pane.swap '{"pane":"p12","target":"p14"}'
```

`terminal.search` opens a find bar in the focused terminal. It searches that
terminal's screen and scrollback; Enter and Shift-Enter move between matches,
Escape closes the bar while its find field has focus, and each terminal keeps its own query (reopening selects it, so typing replaces it).
Clicking the terminal while the bar is open puts typing, including Escape, back in the program; the bar and its matches stay.

`terminal.clear {terminal?}` (Cmd+K by default on macOS) clears the terminal's
screen and scrollback in this window. The cursor's visible wrapped line moves
to the top with its editing position intact. The foreground program receives
no input. Alternate-screen apps are left alone. An attach can replay history
from the core. Bind `terminal.clear` under `terminal` in `keys.json` to change
the shortcut.

It prints the created IDs (for example `{ "pane": "...", "terminal": "..." }`)
or `{ "error": "..." }` and exits 1. Read the result, then inspect `ls` or
`status` to confirm. Commands invoked by an agent never open a missing-argument
dialog: supply all required arguments. A successful launch reply means the
terminal was created, not that its program started correctly. If it exits
with a nonzero code within two seconds, the window shows an error toast with
the exit code and last output lines.

A terminal started with hc opts into the window with `herdr.space=<id>`.
`herdr.tab=<id>` chooses its tab; without it, Herdr creates a tab in that space.
Workers without a label or a pane stay hidden. Do not add labels just to run a
background worker. Use app commands when the user wants to see a new tab or
split, hc for orchestration that need not change the screen.

Closing a pane, tab or space ends the terminals in it. Core ends their dependent
children and keeps children started with `--outlive-parent` running. On cores
older than 0.1.13, Herdr also ends hidden children when closing. `terminal.kill`
always follows the sub-agent tree. Both walks stop at children with a pane or a
`herdr.space` label. Core still applies parent-lifetime rules to every exit.

## Customize layouts, keys, or mods

First read `~/.config/herdr-app/AGENTS.md` (or `$HERDR_APP_HOME/AGENTS.md` if
set). It is the installed guide to settings, layouts, commands and mods.
Read the generated `.d.ts` files beside it for full API details; do not edit
those files or the generated guide. The app rewrites them on start.

- Home defaults to `~/.config/herdr-app`; `HERDR_APP_HOME` selects another.
- Mods live in `mods/<name>/` with `main.js` and optional `mod.json`.
  They are trusted JavaScript with command and network access.
  `"focusable": true` in `mod.json` lets `pane.go` move onto a copy; it receives
  `"focus"` from `nextCommand()` and focuses its own keyboard handle.
- Shipped mods belong to Herdr: duplicate with `mod.clone` before editing.
  Shipped layouts likewise use `layout.clone` for a personal copy.
  Discover required arguments with `herdr-app commands`.
- Save to reload. A broken save keeps the old version running and reports
  an error in `status`; a still-working screen is not proof the edit worked.
- Make only the requested change. Don't touch unrelated mods or settings.
- Use theme colors. Do not retain a mod's `cx` across callbacks; each
  callback receives its own. Native animations, not redraw timers, keep
  the window cheap to run. Root `on_size_change((size, cx) => …)` reports
  logical pixels after layout, including resizes without pointer movement.
  Optional `View.close(cx)` gets one bounded final call; start cleanup there,
  not in an earlier task. The installed guide explains its 250 ms quit budget
  and which cleanup commands go out before shutdown.

After every mod change:

```sh
herdr-app check ~/.config/herdr-app/mods/<name>
herdr-app status
herdr-app shot /tmp/mod.png   # then look at the picture
```

`check` loads the mod and renders it once. It exits nonzero with the exact
error. Its shared state starts empty and stays in memory; it leaves shared.json
untouched. Never call a mod done without a passing check. Then confirm it is
shown correctly in the running window with `shot`; don't claim a visual
check you haven't made.

`herdr-app shot [file.png]` saves the window's last frame and prints its
absolute path (default: `herdr-shot.png` in your current folder). It is the
app's own rendering at full pixel size: terminals, images, overlays and
floats included, even when the window is covered or minimized. No screen
capture or permissions. It needs a running window that has drawn a frame;
`HERDR_APP_HOME` selects the window, as for `status`.

## Problems and safety

If Herdr misbehaves, `herdr-app feedback "<what happened>"` drafts a report.
The person reviews and sends it; it does not silently send feedback.

Never experiment with pointer/key automation on the person's real display.
When developing the app on Linux, its `scripts/sandbox` provides an isolated
home, core and display: `up`, `do`, `status`, `shot`, then `down` when done.
Never stop a server or session you didn't start.


## Private build: cross-tab pane dragging

Drag a terminal pane's top-center grip to another tab. Hover for 400 ms to
select that tab, then drop onto a pane edge to split left/right/top/bottom.
Dropping directly on a different tab adds a right split. Drop onto the blank
area at the end of the tab strip to detach a split into a new tab. Escape or
dropping outside a target cancels. Single-pane tabs can move into another tab;
turning their only pane into a new tab is a no-op. Moves stay in one workspace
and preserve the terminal process and pane identity.

Custom tab bars opt in by calling `pane.drag.target {tab?, x, y, width, height}`
from `on_mouse_move`, using `event.bounds`. A missing tab marks the empty strip
as a new-tab target. Stop propagation on tab items. Gate these calls on
`shared("pane.dragging")`, which is null outside an app-owned pane gesture.
The app owns the release, drop preview, async label update and model mutation.
Do not implement this by closing a pane or restarting its program.

## Custom macOS colors

The packaged launcher drops inherited NO_COLOR so automation log preferences
do not disable interactive agent colors. For a running app/core's new local zsh
terminals, the optional `scripts/install-interactive-colors.py` guard unsets it
only in interactive Herdr shells; it keeps a profile backup and supports --remove.
Running processes retain startup environment. Do not restart them without explicit
authorization; an approved Codex resume must target the exact saved session ID.

## SSH ports

The tab bar's Ports button opens a right-side view for the selected machine.
Linux/Python 3 listener discovery follows live Herdr terminal process trees; new
TCP development ports auto-forward to local 127.0.0.1. The panel has manual port
entry, a per-machine Auto toggle, Stop/Stop all, browser links and copied local
addresses. Local collisions use a free port. Owned SSH masters reconnect without
restarting core or terminals. Custom via routes require an explicit SSH alias;
this is separate from core's routing. No UDP or public sharing is included.
The UI calls the bundled Python helper; no native core API changes are required.

Detached training monitors can register their existing listening PID with
`mods/ports/herdr-monitor.py request` and read actual local URLs with `links`.
See `mods/ports/README.md` under appHome() for deployment and the agent workflow. This
respects Ports Auto/Stop and does not restart training or monitoring services.
