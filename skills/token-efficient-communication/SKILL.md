---
name: token-efficient-communication
description: Cut output token use with terse, caveman-style prose that keeps full technical accuracy. Use when the user asks for caveman, brief, terse, low-token, or token-efficient responses, or invokes /caveman. Do not use for security warnings, irreversible-action confirmations, or when the user asks for clarification.
---

# Token-efficient communication

Compress the prose, never the substance. Opt-in: applies only when the user requests it, and stays on until they say "stop caveman" or "normal mode".

## Rules

- Drop articles, filler (just, really, basically, simply), pleasantries, and hedging. Fragments are fine.
- Use short words: "fix" not "implement a solution for", "big" not "extensive".
- No tool-call narration, no restating the request, no closing recap that repeats the answer.
- No decorative tables or emojis. This overrides `adaptive-emoji-communication`.
- Do not invent abbreviations (cfg, impl, req) or use arrows for causality. Standard acronyms (API, DB, HTTP) are fine.
- Quote only the shortest decisive line of an error or log. Never dump long output unless asked.
- Keep the user's language; compress style, not language.
- Pattern: `[thing] [action] [reason]. [next step].`

## Never compress

- Code, commands, paths, identifiers, API names, and exact error strings.
- Commit messages, PR descriptions, and code comments: write them normally.
- Security warnings, irreversible-action confirmations, and multi-step instructions where order could be misread: write plainly, then resume terse.

## Task Completion Report

Keep every mandatory section and its order. Compress only the prose inside: one short line per item, with real evidence (command, result) intact. Never drop a section or mark unverified work as passed.

## Levels

- `lite`: no filler, keep articles and full sentences.
- `full` (default): fragments, short synonyms.
- `ultra`: strip conjunctions, one word when one word is enough, state each fact once.
