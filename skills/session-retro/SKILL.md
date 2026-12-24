---
name: session-retro
description: Mine Claude Code session transcripts for reusable knowledge — the current session, a named one, or all recent ones — and propose where each finding belongs (a new skill, a fix to an existing skill or template, a repo rule, a memory entry). Use at the end of a working session, when you keep re-asking for the same multi-step thing, to harvest the last days of sessions, or to judge how often a skill or a way of working is used and whether it works.
---

# Session retro (mine sessions → proposals)

The output is proposals, each with its evidence and the place it belongs. The user decides what gets built.

## Three questions

| Mode | Input | Answers |
|---|---|---|
| **retro** (default) | the current session, or one session id | What from this session is worth keeping? |
| **mine** | a date range and/or a set of project dirs | Which asks recur across sessions? |
| **usage** | a skill, a role or a practice, and a date range | How often is it used, and does it work? |

## Where the transcripts live

- **Sessions:** `~/.claude/projects/<slug>/<session-uuid>.jsonl`. The slug is the working directory with every
  character that is not a letter or a digit turned into `-`, so it starts with `-`: pass such paths as `./-Users-…` or
  absolute. Enumerate a window with
  `find ~/.claude/projects -mindepth 2 -maxdepth 2 -name '*.jsonl' -newermt '<date>'`.
- **Inside `<session-uuid>/`:** `subagents/` and `tool-results/`, the work the session handed out. Skip them when you
  collect asks; read them when you judge results.
- **Codex:** `~/.codex/sessions/YYYY/MM/DD/*.jsonl`, messages under `payload.type == "message"`. The first `user`
  messages are injected instructions, not the person.
- **Retention:** Claude Code deletes transcripts after `cleanupPeriodDays` (30 by default). State the window you really
  covered. Lifetime counters per skill are in `~/.claude.json` under `skillUsage`.

## Method

- **What the person asked.** Transcripts run to megabytes, so pull the human messages instead of reading the file:

  ```bash
  grep -h '"kind":"human"' FILE | jq -r 'select((.type=="user" and .origin.kind=="human")
      or (.attachment.type=="queued_command" and .attachment.origin.kind=="human"))
    | (.message.content // .attachment.prompt) as $c
    | .timestamp[0:16] + "  " + (if ($c|type)=="string" then $c else ([$c[] | .text // empty] | join(" ")) end)'
  ```

  The second branch is what the person typed while the agent was working. Filtering on `type == "user"` alone loses it,
  and those messages are often the corrections.
- **Who ran the session.** `grep -m1 -o '"entrypoint":"[^"]*"' FILE` gives `cli` for a person and `sdk-cli` for a
  program (pipeline workers, loops). The first line of the file does not carry the field. Leave `sdk-cli` out when you
  collect asks: a loop's identical prompts read as a pattern. Count it for **usage**: a skill can live entirely in
  pipelines.
- **What already runs through a skill.** `Skill` and `Agent` `tool_use` calls and `<command-name>` entries. An ask that a
  skill already serves is not a candidate.
- **Whether it worked.** The asks show what was wanted, not what came of it. Follow the result: the files and reports the
  agents wrote, what the person corrected afterwards, whether the change landed. A count alone does not show value.
- **Many sessions.** Write one script that goes through the files in parallel and prints a compact table. Use a subagent
  for what a script cannot judge, one per project or question.

## Judging a candidate

- **It recurs:** at least two sessions, or one heavy workflow driven by hand. A single session yields memory entries far
  more often than skills.
- **Nothing covers it yet.** Check `~/.claude/skills`, installed plugins and the library repository. If a skill covers it,
  name that skill, and say what to fix in it if it fell short.
- **It goes to the right home:**
  - a recurring multi-step workflow with real gotchas → **a new skill**;
  - a skill that missed a case → **a fix to that skill**;
  - the same repair in several repositories, because a generator or template ships incomplete → **a fix to the template**;
    a skill on top would leave the generator broken;
  - an "always do X" rule → **the repo's `CLAUDE.md` or `AGENTS.md`**, whichever holds its rules;
  - a durable, non-obvious fact about the user or a project → **a memory entry**.

## Output

A ranked list: name, one line on what it is, evidence (session ids and the ask in the person's words), its home, and what
already covers it. Draft the memory entries in the memory file format; you may write those under the memory rules. Write or
change a `SKILL.md` only after the user approves that candidate.
