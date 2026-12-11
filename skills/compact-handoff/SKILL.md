---
name: compact-handoff
description: Write a terse, token-cheap handoff note so another agent or a fresh session can continue work without rereading history. Use when the user says handoff, hand off, continue in a new session, context is long, or invokes /caveman handoff, and when delegating to a subagent.
---

# Compact handoff

Pass state, not story. Receiver starts cold: give only what it cannot rediscover cheaply. Write in the `token-efficient-communication` style when that skill is active.

## Note format (target under 200 words)

1. **Goal**: one line, the user's actual ask.
2. **Done**: changed files with one-line why each; checks run and their result (command + pass/fail).
3. **State**: branch, uncommitted work, running processes, failing test or error (shortest decisive line).
4. **Decisions**: choices made and rejected, with the reason, so the receiver does not reopen them.
5. **Next**: ordered concrete steps; the first one executable immediately.
6. **Not verified / risks**: skipped checks, assumptions, known limits.

## Rules

- Reference by path and line (`src/a.ts:42`); never paste file contents the receiver can read.
- Quote exact commands and error strings; summarize everything else.
- Omit history of dead ends unless a rejected path would tempt the receiver.
- Never include secrets, tokens, or personal data; name where they live instead.
- State unverified items as unverified; do not report assumed success.
- For a subagent, add acceptance criteria and which files it may touch; for parallel agents, no two share files.
