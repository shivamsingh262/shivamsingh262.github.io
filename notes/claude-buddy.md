---
title: Claude Code notifications on macOS: a desktop buddy that knows when a session needs you
date: 2026-12-18
description: Claude Buddy is an open-source macOS app, driven by Claude Code hooks, that shows whether each session is working, done or waiting on a permission prompt, with context and cost from the status line. How it's built and how to set it up.
keywords: Claude Code notifications, Claude Code hooks, Claude Code permission prompt, Claude Code macOS, Claude Code multiple sessions, Claude Code status line, SwiftUI, macOS menu bar app
---

[Claude Buddy](https://github.com/shivamsingh262/claude-buddy) is a small
animated character that sits on the macOS desktop and shows what my Claude Code
sessions are doing. It dozes when nothing is happening, types while Claude
works, jumps when a session is done, and waves with a red **Need you!** bubble
when one is stuck on a permission prompt. Click it and you're back in that
session's terminal tab.

![Every buddy in every state: idle, working, done, needs you, error](/notes/claude-buddy/gallery.webp)

The problem it solves is the one you get with three or four sessions in
different tabs: one of them has been waiting on "Allow Bash?" for ten minutes
and you didn't notice. I wanted something I could see out of the corner of my
eye without switching windows, and that would tell me which session it was.

It's an unofficial project, not made by or affiliated with Anthropic.

## What it shows

Each session is in one of a few states, and the buddy shows the most urgent:

| State | Comes from | What the buddy does |
| --- | --- | --- |
| Needs you | `PermissionRequest`, `Notification` | waves, glows, **Need you! · Bash** |
| Error | `StopFailure` | the same, with **Oops!** |
| Done | `Stop` | jumps, confetti, **Done!** with the project name |
| Working | `UserPromptSubmit` | focused face, typing dots |
| Usage limit | `StopFailure` with `rate_limit` | dozes under **Limit · back at 3:45pm** |
| Idle | nothing going on | dozes, the odd "z" |

A red badge counts the sessions waiting on you. Hover over the buddy and you
get a list of every session: project and branch, state, how long it's been,
what it's waiting for, todo progress (*3/7*), and which tool has been running
for a while (*Running Bash · 6m*). Click a row to jump to it, or press ⌃⌥B from
anywhere to jump to the most urgent one.

When Claude starts subagents, a small copy of the buddy pops out of its side
for each one and hops back in when it finishes, so you can see parallel work
going on without reading anything.

## Hooks do all the work

Claude Code runs a command on each [hook](https://code.claude.com/docs/en/hooks)
event and pipes the event to it as JSON. The installer adds one small bash
script, `claude-buddy-hook.sh`, to fourteen events, from `SessionStart` to
`SessionEnd`. The script keeps a handful of fields (event name, session id,
folder, tool name, notification type, agent id) and POSTs them to the app on
`127.0.0.1:47821`.

A hook runs on every tool call, so it must never slow Claude down or block it.
The whole send happens in a background subshell, with tight timeouts, and the
script exits 0 straight away:

```bash
{
  # ...pick the fields, find the terminal tab and the git branch...
  printf '%s' "$body" | curl -s -o /dev/null --connect-timeout 0.5 --max-time 2 \
      -H 'Content-Type: application/json' \
      -H "X-ITerm-Session-Id: ${iterm//$ok/}" \
      -H "X-TTY: $tty" \
      --data-binary @- "http://127.0.0.1:$port/event"
} </dev/null >/dev/null 2>&1 &

exit 0
```

If the app isn't running, the POST fails quietly and Claude never knows.
Prompts, tool inputs and tool output never leave the script: only the fields it
picks out are sent.

Some states took more than one event to get right:

- **Approving a prompt.** There's no event for "you clicked Allow". Without one,
  the buddy would keep saying *Need you!* until Claude finished the turn. So
  `PostToolUse` (and `PostToolUseFailure`) for the tool that asked, from the
  agent that asked, puts it back to *Working*. A parallel tool finishing first
  doesn't count.
- **Usage limits.** A rate limit ends the turn with `StopFailure`, which would
  otherwise look like an error. The buddy treats it as a rest instead: no
  sound, no badge, and the reset time, matched from the error message, in the
  bubble. It wakes when Claude Code resumes on its own.
- **Subagents.** `SubagentStart` and `SubagentStop` carry an `agent_id`, so the
  app keeps a set of ids per session, not a counter. A repeated start or a stop
  for an internal agent can't throw it off.

There's more on these, event by event, in
[Claude Code hooks: what each event tells you](/notes/claude-code-hooks-events/).

## Context and cost from the status line

Hooks don't say how full the context window is or what a session has cost. The
[status line](/notes/claude-code-status-line/) does, so the installer puts a
small bridge script in the `statusLine` slot. It runs your own status line
command on the same input, so your output is unchanged, and in the background
sends the app three numbers: session id, context percentage and cost.

The session list then shows *Working · 12m · 62% · $1.40*. Past 80% context a
small gauge appears on the buddy, so you know a compaction is coming, and you
can set a cost cap per session that turns its row orange.

## Jumping back to the right tab

The hook also reports which terminal and tab it runs in, from environment
variables like `ITERM_SESSION_ID` and `WEZTERM_PANE`, and the tty it finds by
walking up its parent processes. Clicking the buddy uses that:

- **iTerm2** goes to the exact window, tab and split pane, through AppleScript.
- **Terminal** goes to the exact tab, matched by its tty.
- **WezTerm** goes to the exact pane with `wezterm cli activate-pane`.
- **Ghostty, VS Code, Cursor, Warp, kitty** and others are brought to the front.
  None of them has a reliable way to pick a tab from outside.

Every value is checked against what those IDs look like before it's used, since
it ends up in an AppleScript or a command.

## Drawn in code

There are eight buddies: Mochi the apricot dumpling, Bolt the robot, Puff the
cloud, Prickle the cactus, Pip the chick, Inky the octopus, Sherlock, and Swirl,
a flock of dots inside an invisible circle. Each is one Swift file drawn in
SwiftUI on a shared 160×140 canvas, with no image assets. The face, bubbles,
badge, sounds and the motion for each state are shared, so a new buddy is
mostly its body and a few touches of its own: Prickle's bud blooms when it's
done, Inky puffs ink on errors.

`scripts/new-buddy.sh Fizz` scaffolds a working one, and
`scripts/fake-events.sh demo` runs it through every state without Claude Code.
The app can also render every buddy in every state to PNGs, which is how the
gallery above was made.

## Watching the Mac too

Since it already knows when sessions are working, it keeps an eye on the Mac:

- **Keep awake.** While any session works, it holds the same power assertion as
  `caffeinate -i`, so a long run isn't cut off by idle sleep. It lets go when
  nothing is working.
- **Low battery and offline.** A blinking battery or a struck-through Wi-Fi
  sign shows next to the buddy while a session works, so you know why it might
  fail.
- **On a call.** If the microphone or camera is in use, it goes quiet and fades
  until a session needs you.

All of it follows notifications from macOS, so nothing polls.

## Beyond Claude Code

Two smaller pieces use the same pipe:

- **`buddy-run make test`** shows any long command as a job: *Working*, then
  *Done!* or *Oops!* with the exit code. Only the program name and a subcommand
  are sent, never the other arguments, since they may hold secrets.
- **`GET /state`** and **`GET /events`** (Server-Sent Events) expose what the
  buddy shows, so tmux, SketchyBar or SwiftBar can show it too. The repo has
  ready-made scripts for all three.

## Setup

You need macOS 14 or later, on Apple silicon or Intel.

**With Homebrew:**

```sh
brew tap shivamsingh262/tap
brew trust shivamsingh262/tap   # Homebrew 7 and later
brew install --cask claude-buddy
xattr -dr com.apple.quarantine /Applications/ClaudeBuddy.app
```

The app isn't notarized, so the last line stops macOS from blocking its first
launch.

**Or download it.** Get `ClaudeBuddy-0.1.0.zip` from the
[latest release](https://github.com/shivamsingh262/claude-buddy/releases/latest)
and unzip it. Move the app into place, and clear the quarantine flag, since the
app isn't notarized and macOS blocks the first launch otherwise:

```sh
mkdir -p ~/Applications
mv ~/Downloads/ClaudeBuddy-0.1.0/ClaudeBuddy.app ~/Applications/
xattr -dr com.apple.quarantine ~/Applications/ClaudeBuddy.app
open ~/Applications/ClaudeBuddy.app
```

On first launch, its **Setup & Health** window offers to connect Claude Code.
It runs the install script in Terminal, so you see the change before it's made.

**Or build it.** With the Command Line Tools (`xcode-select --install`; full
Xcode isn't needed):

```sh
git clone https://github.com/shivamsingh262/claude-buddy.git
cd claude-buddy
scripts/build.sh --install           # build and copy to ~/Applications
scripts/install-hooks.sh --dry-run   # see what would change
scripts/install-hooks.sh             # show the diff, back up, apply
```

The installer only adds entries to `~/.claude/settings.json`, keeps its
formatting, saves a backup and shows the diff before writing. Running it twice
changes nothing, and `scripts/uninstall-hooks.sh` takes it all out again. To try
it without touching your settings, `scripts/dev-claude.sh` starts one `claude`
session with the hooks loaded through `--settings`.

The code is on [GitHub](https://github.com/shivamsingh262/claude-buddy).
