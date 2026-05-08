# hunk-review

> Hunk is a review-first terminal diff viewer for agent-authored changesets.
> — [modem-dev/hunk](https://github.com/modem-dev/hunk)

Claude Code plugin that bridges [Hunk](https://github.com/modem-dev/hunk) and Claude Code, enabling the agent to interact with live Hunk diff sessions directly.

## What it does

When you have a Hunk diff viewer open in your terminal, this plugin lets Claude Code:

1. **Inspect** the changeset structure and raw patches
2. **Navigate** the TUI to specific files, hunks, or lines
3. **Comment** with inline review notes explaining intent, risks, or follow-ups

You see everything in real time on your Hunk screen. The agent never opens the TUI itself — it controls the live session through Hunk's CLI.

## Prerequisites

- [hunkdiff](https://github.com/modem-dev/hunk) installed globally (`npm i -g hunkdiff`)
- A live Hunk session running in another terminal (`hunk diff`, `hunk show`, etc.)

## Installation

```
/plugin marketplace add yoonjong12/hunk-review
/plugin install hunk-review@hunk-review
```

## Usage

Open Hunk in one terminal, then ask Claude Code:

```
"Review this changeset in Hunk"
"Walk me through the diff using Hunk"
"Leave review comments on the Hunk session"
```

The skill activates automatically when your message mentions Hunk review.

## Workflow

```
You: hunk diff --watch          (terminal 1 — TUI open)
You: "Review this in Hunk"      (terminal 2 — Claude Code)
 |
 |-- Agent finds live session
 |-- Reads file/hunk structure
 |-- Navigates to important changes   -->  your TUI jumps to that file/line
 |-- Adds inline comments             -->  your TUI shows the note in real time
 +-- Summarizes findings
```

## What the agent does NOT do

- Does not open `hunk diff` or any interactive TUI command
- Does not modify your code — read-only review only
- Does not work without a live Hunk session — asks you to open one first

## License

MIT
