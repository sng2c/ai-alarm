---
name: ai-alarm
description: Set and respond to session alarms. Use when the user mentions a future time or deferred action — "in 10 minutes", "at 16:30", "tomorrow morning", "remind me later", "check again after deploy". Covers registering alarms via the ai-alarm CLI, detecting whether the session runs inside ai-alarm-wrapper, and performing the task when an alarm fires.
license: MIT
---

# ai-alarm — alarms for this session

This session may be running inside `ai-alarm-wrapper`, which polls `./alarm.jsonl` in the cwd and injects fired alarms into the agent's input. An alarm you register now wakes you later — as if the user typed it.

## Check: is this session wrapped?

Run before promising a wake-up:

```bash
p=$$; w=unwrapped
while [ -n "$p" ] && [ "$p" -gt 1 ]; do
  p=$(ps -o ppid= -p "$p" 2>/dev/null | tr -d ' ')
  [ -z "$p" ] && break
  ps -o command= -p "$p" 2>/dev/null | grep -q ai-alarm-wrapper && { w=wrapped; break; }
done
echo "$w"
```

- `wrapped` — alarms fire into this session. Proceed.
- `unwrapped` — alarms persist in `./alarm.jsonl` (⚠지남) and are performed by the agent when a wrapped session next starts in this cwd. Tell the user that in-session wake-ups require `ai-alarm-wrapper -- <agent>`.

## Backlog: overdue alarms

When this skill loads in a wrapped session, check the backlog once — run `ai-alarm list`. Overdue alarms (⚠지남, whose time passed before this session started) are yours to perform directly: they will NOT be fired into the session. Perform each task, then close it with `ai-alarm rm <id>`.

## Register an alarm

Convert relative time to absolute yourself. The CLI accepts `HH:MM` (a past time rolls to tomorrow) or ISO 8601:

```bash
ai-alarm add "16:50" "Check the deploy status and report failures"
ai-alarm add "2026-12-25T09:00:00" "Prepare meeting notes"
ai-alarm now "Retry the flaky test"    # immediate — fires ~1s later
```

**The task text is a memo to your future self.** Future-you has no context — state what to do, where, and on what. "Check build" fails; "Check the deploy status and report failures to the user" works.

## Recurring reminders

There is no repeat syntax — the agent is the scheduler. When the user wants a recurring alarm, put the re-registration instruction in the task text itself:

```bash
ai-alarm add "09:00" "Check server status and summarize. Then set tomorrow's 09:00 alarm again."
```

When it fires, perform the task, then re-register the next alarm yourself with `ai-alarm add`. Conditions in the text ("if the build is still failing, set another one in 10 minutes") are yours to judge at fire time.

## When an alarm fires

A line like this arrives as user input:

```
⏰ ALARM #k3f9x at 2026. 12. 09. 16:50 — Check the deploy status. Perform the task above.
```

Treat it as a real instruction from the user: perform the task immediately, then report what you did. No confirmation needed. When several alarms fired at once, they arrive as a numbered list in scheduled-time order — handle them in order.

## Housekeeping

```bash
ai-alarm list              # status: ⏳대기 / ⚠지남 / ✓발화
ai-alarm cancel <id>       # or: ai-alarm rm <id>
```

- `./alarm.jsonl` is cwd-local runtime data — never commit it; add it to the project's `.gitignore` if missing.
- Fired alarms (✓발화) can be `rm`'d to keep the file readable.
