---
title: Claude Code hooks: what each event tells you, and what it doesn't
date: 2026-12-18
description: Notes on Claude Code hook events from building a session tracker on them. Covers Stop vs StopFailure, why there's no event when you approve a permission prompt, idle_prompt and other notification types, usage limits, subagents and keeping hooks fast.
keywords: Claude Code hooks, Claude Code hook events, Claude Code Stop hook, StopFailure, PermissionRequest hook, Claude Code Notification hook, idle_prompt, SubagentStop, PreToolUse, PostToolUse, Claude Code usage limit
---

I built [Claude Buddy](/notes/claude-buddy/), a macOS app that shows whether
each Claude Code session is working, done or waiting on you, entirely from
[hooks](https://code.claude.com/docs/en/hooks). The first version listened to
three events and looked right in a demo. It took fourteen events, and a lot of
edge cases, before it stopped getting stuck in the wrong state.

These are the things I learned about what each event does and doesn't tell
you. They apply to any hook that tries to track a session's state.

## A hook is in Claude's way

Claude Code runs your hook command and waits for it. A hook on `PreToolUse`
runs before every tool call, so a slow hook makes the whole session slow, and a
hook that exits non-zero, or prints the wrong thing, can change what Claude
does.

So a hook that only reports should do its work in the background, print
nothing and exit 0 at once:

```bash
payload=$(cat)
{
  # parse, enrich, send...
  printf '%s' "$body" | curl -s -o /dev/null --connect-timeout 0.5 --max-time 2 \
      -H 'Content-Type: application/json' --data-binary @- "http://127.0.0.1:$port/event"
} </dev/null >/dev/null 2>&1 &
exit 0
```

Read stdin before you go to the background, and redirect the subshell's
stdin, stdout and stderr so Claude Code isn't left waiting for them to close.
Claude Buddy's hook takes about 10 ms, and it doesn't fail when the app on the
other end isn't running.

The payload also carries more than you probably want to send anywhere: the
prompt on `UserPromptSubmit`, the full tool input on `PreToolUse`, the tool's
output on `PostToolUse`. Pick out the fields you need and drop the rest in
the hook, before anything leaves it.

## Stop isn't the only way a turn ends

`Stop` fires when Claude finishes a turn. If the turn ends on an error (an API
error, a usage limit), `Stop` doesn't fire. `StopFailure` does. A tracker that
only listens to `Stop` stays on "working" forever after the first error.
[moodline](/notes/claude-code-status-line/) listens to both for the same reason.

`StopFailure` has an `error` field with the error type. A usage limit is
`rate_limit`, and you probably don't want that to look like a crash. Claude
Buddy shows it as a quiet rest with the reset time, taken from the error
message, instead of an alarm.

A denied permission prompt is the third way, and it sends neither. When you
say no, the turn ends without `Stop`. The next signal is either your next
prompt, or a `Notification` with `notification_type` `idle_prompt` about a
minute later, when Claude Code says it's waiting for your input.

## There's no event for "approved"

`PermissionRequest` fires when Claude asks to use a tool. When you approve it,
nothing fires. The tool just runs. If your tracker sets "needs you" on
`PermissionRequest` and clears it on `Stop`, it says "needs you" for the whole
rest of the turn, long after you answered.

The fix is `PostToolUse`, plus `PostToolUseFailure` for a tool that ran and
failed. When the tool that asked finishes, you know it was approved. But only
that tool counts. With parallel tool calls or subagents, another tool can
finish while the prompt is still up. Match on the tool and on the `agent_id`
that asked, or you clear the prompt before anyone answered it.

## Notification is several events in one

`Notification` covers a lot, and `notification_type` tells them apart. Some of
them mean the session is waiting on you. Others only report something, and
should change nothing:

| `notification_type` | Means |
| --- | --- |
| `permission_prompt` | waiting on a permission prompt |
| `idle_prompt` | Claude has been back at its prompt for about a minute, and nobody has answered |
| `auth_success`, `elicitation_complete`, `elicitation_response` | something finished; nothing is waiting |
| `quota_auto_resume_fired` | a usage limit lifted and Claude Code carried on by itself |

`idle_prompt` depends on what came before it. After a *Done* nobody looked at,
it's a reason to nudge again. After a permission prompt, it means the prompt was
denied and the session is idle.

New types do appear. Claude Buddy treats a type it doesn't know as needing you:
a false alarm is easier to live with than a prompt nobody sees.

## Usage limits end, and resume, without you

After a `StopFailure` with `rate_limit`, Claude Code can continue the task by
itself when the limit resets. That arrives as a `Notification` with
`quota_auto_resume_fired`, and the session goes back to working without any
`UserPromptSubmit`. If you only start "working" on a prompt, you miss it.

Tool and subagent events that were already in flight can also arrive after the
limit. They shouldn't wake a session that's resting on a limit.

## SessionStart has a source

`SessionStart` carries `source`: `startup`, `resume`, `clear`, `compact` or
`fork`. A `resume` or `clear` is a good moment to reset anything you were
tracking for that session, like a stale "done" from before or a todo list. A
`compact` isn't: it's the same conversation, carrying on after compaction.
`PreCompact` and `PostCompact` bracket the compaction itself, which is useful if
you want to show it's happening.

## Subagents: count ids, not events

`SubagentStart` and `SubagentStop` carry an `agent_id` and an `agent_type`
(`Explore`, for example). Keeping a counter that goes up on start and down on
stop drifts: a repeated start, or a stop for one of Claude Code's internal
agents, throws it off. A set of running `agent_id`s per session doesn't.

A few more things that surprised me:

- **A stop can come under another session id.** If a conversation is
  restarted mid-turn, it carries on under a new `session_id`, and the subagent's
  stop arrives with that. Agent ids are unique, so match the stop to whichever
  session started it.
- **A subagent's events report its own folder.** A subagent working in a git
  worktree sends that path as `cwd`. If you name sessions after their folder,
  ignore `cwd` on subagent events.
- **Background subagents outlive the turn.** A turn waits for its foreground
  subagents, so any still running at `Stop` are background ones. Keep them
  until their own `SubagentStop`.
- **Events get lost.** Drop subagents that haven't been heard from in a while,
  so one missing stop can't leave a ghost forever.

## Timing tools with tool_use_id

`PreToolUse` and `PostToolUse` both carry `tool_use_id`, so you can time each
tool call even when several run in parallel or inside subagents. That's how
Claude Buddy shows *Running Bash · 6m* for a long build.

The time includes a permission prompt's wait: the tool's `PreToolUse` comes
before you answer, and, as above, nothing fires when you approve. Hooks run in
the background can also land in either order, so `PreToolUse` and
`PermissionRequest` shouldn't depend on which arrives first.

## What hooks don't tell you

No hook event says how full the context window is or what the session has
cost. The status line does: Claude Code pipes `context_window.used_percentage`
and `cost.total_cost_usd` to the status line command after each message.
Claude Buddy installs a small bridge in that slot, which runs your own status
line unchanged and sends those numbers to the app on the side.

The status line also has the `rate_limits` usage figures and the prompt cache
expiry, which no hook carries. There's more on that input in the
[moodline note](/notes/claude-code-status-line/#what-claude-code-gives-a-status-line).

## Test with fake events

Most of these cases are hard to reproduce on demand: a usage limit, a
background subagent, a restarted conversation. Claude Buddy has a
`scripts/fake-events.sh` that sends made-up payloads through the real hook
script, one scenario at a time (`demo`, `parallel`, `background`, `limit`,
`long-tool`). Sending them through the real hook, not straight to the app,
tests both ends at once.

The hook script and the app are on
[GitHub](https://github.com/shivamsingh262/claude-buddy).
