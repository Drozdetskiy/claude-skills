# Templates

## `team/README.md`

```markdown
# The team that <does what>

<Who asked for it, when, where the decision is recorded.> The lead is <session name>. The person speaks with the lead only.

| Role | Brief | Runs on | Window |
|---|---|---|---|

## Read first
<the map of the work, the main document, the reports a newcomer needs; on the first day the problem itself, in the person's words>

## How we talk
- A task is a file `tasks/<role>/NN-<slug>.md`. Do them in order.
- The answer is `results/<role>/NN-<slug>.md`; when it is complete, create the empty file `NN-<slug>.done` beside it. Nothing else reaches the lead.
- If the next task file exists, go on with it. Otherwise stop: the lead types a pointer into your terminal.
- Blocked on a decision: finish what does not depend on it, then add a section "Needs the lead" with the question and your
  recommendation, and only then create the marker. If nothing is left to do without the answer, that is at once.
- An answer has three parts: **Facts** with their evidence, **Inferred**, **Not done or not found**. At most 800 words, tables included; more goes into an
  appendix file. A measured value carries its date and versions; a time comes from a clock.

## Rules for everyone
- Delete only by a literal absolute path. Never `rm` with a variable or `$(...)` in the path, guarded or not. When the path is computed, print it in one call
  and delete it by its literal text in the next. Put this rule into every subagent prompt.
- Never print, copy or commit a secret. Test data is invented.
- Stop only the processes you started, by PID.
- Do not touch: <pools, services, other people's clones and work directories>. Read other repositories from your own clone under `~/.cache/<task>/`.
- Nothing leaves the team: no push, no issue, no comment, no message. Web requests carry no names of people, companies or projects.
- Write only in <places>. <The main document> belongs to the lead. The lead commits.
- Plain shell, no zsh-only expansions: a command the permission check cannot read stops at a prompt.
- One window per role. One heavy job at a time on this machine.
- Ask the lead first: a real login, a running service, an install, a virtual machine, anything your brief does not allow.
```

## `team/<role>.md`

```markdown
# <Role>

<One sentence: what you do for this work.> Read [`README.md`](README.md) first: its rules bind you.

## Character
<from ROLES.md, adapted>

## Your ground
<what you look at; what the lead already has, so that you do not repeat it; what is out of scope>

## Where you work
<clones, folders, machines; what is allowed without asking>
```

## `team/tasks/<role>/NN-<slug>.md`

```markdown
# <Role> NN: <the question>

## Why
<What decision waits for this. What was taken from your last task and what has changed since.>

## What to do
<Numbered. For a probe: the cases and both controls. For a review: the claims to judge, one by one.>

## Done when
<The file, its shape, its maximum length, the last line that answers yes or no.> Then the `.done` marker.
```

## A team on duty: routing table and event

In `team/README.md`:

```markdown
## Who takes what
| What happened | Who takes it | What the person gets | Starts without asking |
|---|---|---|---|
| A question in Slack that waits for the person's answer | code reader, then skeptic | a proposed answer with its evidence | the investigation |
| A request to review a pull request | review owner | findings and the text of the review | the review pipeline, if it publishes nothing |
| A build failed on our branch | area expert | the cause and a proposed fix | the investigation |
| Anything else | lead | one line | nothing |
```

`team/events/<YYYYMMDD-HHMM>-<slug>.md`, written by the watcher; the cursor of every source is in `team/work/watcher/`:

```markdown
# <What is asked, in one sentence>
- Source: <link> · <who> · <time of the message> · seen <time from a clock>
- Row: <row of the table>; sure or not, and why
- Said: <short exact quote; no attachments, no secrets>
- Around it: <earlier messages or open events it belongs to>
- State: new | <role> has it | waits for the person | closed: <how>
```

To ring a role the watcher types the pointer into its window as the lead does (below). It looks on a timer of its own session (Claude: `/loop 10m <the pointer to its brief>`),
or a background script waits for something new and its end wakes the session.

## Starting a session (Rex)

`<mode>` is the permission mode the person approved in step 5, for example `auto` or `bypassPermissions`.

```bash
# Claude
rex window new <team>-<role> --focus=false --interactive -c "$PWD" --json -- \
  claude --model claude-opus-5-6 --effort xhigh --permission-mode <mode> -n <team>-<role> \
  "Read <dir>/team/README.md and <dir>/team/<role>.md. They are your brief. Then do the task files in <dir>/team/tasks/<role>/ in order."

# Codex: a sandbox that writes in the working directory and in the folders you name
rex window new <team>-<role> --focus=false --interactive -c "$PWD" --json -- \
  codex -m gpt-6.3-astra -c model_reasoning_effort="high" -c sandbox_workspace_write.network_access=true \
  -c 'sandbox_workspace_write.writable_roots=["<absolute folder>"]' --search -s workspace-write -a never "<the same text>"
```

Save the `block_ids[0]` of the answer in the roster. Then, after some twenty seconds, `rex capture -b <block> --trim | tail -15`.

The next task, typed into the terminal:

```bash
rex send -b <block> 'Lead: <what I took from your last result>. Next: <dir>/team/tasks/<role>/NN-<slug>.md' && sleep 1 && rex send-key -b <block> enter
```

Waiting, as one background command per marker you expect (in `bash`: zsh fails on a pattern that matches nothing):

```bash
bash -c 'until [ -f <dir>/team/results/<role>/NN-<slug>.done ]; do sleep 20; done; echo "<role> NN is in"'
```

A single task, or no Rex: for Claude the same pointer is the prompt of a background subagent, and its return replaces the marker. For Codex use
`codex exec` in the background with the same pointer and the same `-m`, `-c` and `-s`; it takes neither `-a` nor `--search`. Files are written in the language of the repository.
