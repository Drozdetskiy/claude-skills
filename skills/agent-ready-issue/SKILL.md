---
name: agent-ready-issue
description: Bring a GitHub issue (or a batch) into the shape an agent pipeline executes unattended — learn the repo's house issue format from its templates, rules and recently-executed issues, fold comment rulings into the body, re-verify every cited path, count and line at HEAD, rewrite to why + expected result (the planner owns how), apply the Opus 5.5 prompting guide (Done when, stop rule, checklist file, mark-unconfirmed, blocking-only review), decompose into one-PR tasks, and publish only after approval. Use when normalizing or reviewing issues before an agent or pipeline picks them up, filing an issue from a session's findings for an agent to implement, or checking that queued tasks follow the Opus 5.5 guide.
---

# Agent-ready issue (house format + Opus 5.5 guide)

Battle-tested: distilled from the recurring ask "bring this issue to our accepted format and
to the Opus 5.5 guide", re-driven by hand in ~6 sessions over three days on a production repo
whose issues are executed unattended by an agent pipeline (planner → implementer → reviewer).
The core fact: **the issue BODY is the whole spec.** The executing agent never sees the chat
that produced the issue, and the pipeline's planner and reviewer typically read no comments.
Whatever is not in the body does not exist for them; whatever is wrong in it is executed
faithfully.

For a spec that lives in a file and is handed to a separate session, use `task-handoff-spec`.
This skill is for issues as the unit of dispatch.

## Steps

1. **Learn the house format from the repo, not from this skill.** Read, in this order:
   the repo's agent-rules files — **both `CLAUDE.md` and `AGENTS.md`**, at the root and in the
   subtrees the task touches. A repo may keep either one, both as distinct files, or one as a
   symlink or `@`-import of the other, so read every one that exists. Then the contributing
   docs, the project's memory notes on task text, `.github/ISSUE_TEMPLATE/`, and 2–3
   **recently closed issues the pipeline executed successfully** — the strongest evidence of
   what works. Record the section
   order, the exact heading spellings, and every field the pipeline reads and **where** it reads
   it (a body heading it executes verbatim such as `## Review probes (mandatory)`, a
   review-mode or feature-branch line it reads from a comment or label). The house format wins
   wherever it disagrees with the defaults here. Done when you can name every section and
   field a dispatched issue must carry. With no house format at all, start from
   [`templates/issue-body.md`](templates/issue-body.md).
2. **Read the issue's current state, comments included**, plus the linked issues, PRs and
   docs. Every ruling settled in a comment gets folded into the body: a comment binds nobody
   downstream. Re-measure the **premise** before polishing: if the incident the issue was
   filed for does not reproduce on this codebase, the deliverable is that verdict, not a
   better-worded body.
3. **Verify every factual claim at HEAD** of the branch the task will be based on:
   - `git ls-files` each cited path — a gitignored file is unreachable from any worktree run;
   - re-run the grep behind every count and every location, cite `file:line`, and state the
     SHA it was measured at (`## Why (measured at <branch> <sha>)`);
   - for anything that must *read* a value, name the data channel carrying it and confirm it
     exists and is bound to that consumer — otherwise the task is a wiring change, not the
     one-liner the body implies;
   - walk every conditional path: which leg produces which evidence, and what happens on the
     leg where it is absent;
   - confirm every command the body prescribes exists in this repo.
   Mark whatever you could not confirm and say where you looked. Done when every claim in
   the draft is either cited at a SHA or marked unconfirmed.
4. **Rewrite to why + expected result.** Lead with the problem and who it hurts, as a concrete
   scenario. Then numbered, observable outcomes, each checkable from outside and tied to an
   acceptance cell. Keep the mechanism out: no step-by-step edits, call-site lists or design
   choices — the planning stage owns *how*, and a how-heavy body goes stale as lines move.
   Pre-rule every fork that changes the **result** (a bound, whether a failure is permanent,
   what the operator sees), with the ruling's date and rationale, because a dispatched agent
   that stops to ask blocks its run. Scope (may touch / stay out of) and the review probes stay
   concrete: they are partition and verification, not implementation.
5. **Apply the Opus 5.5 guide** (https://claude.dev/blog/getting-the-most-out-of-opus-5-5/,
   2026-09-22 — re-read it with WebFetch; where it says more than this list, the article
   wins):
   - the task-control block from the template's `## How to run this task`: the finish line
     as one **Done when** line, the **stop rule** (keep going without a ruling; escalate only
     when blocked; stop before anything destructive), a **checklist file** outside the repo
     for multi-item tasks, **what is left for the owner** at the top of the PR, **mark what
     could not be confirmed**, and a **blocking-only review** (file:line, why, how to show it
     fails);
   - no "think hard", "think carefully" or "step by step" lines, and no request to show
     reasoning in the reply — ask for the specific output instead ("in three sentences, why
     this approach");
   - design tasks list the concrete styles to leave out, not "avoid a generic look";
   - an audit or migration across many areas says: one subagent per area, check each one's
     evidence before accepting it, finish with one table;
   - screenshots and charts are attached, not retyped.
6. **Decompose.** One task = one PR, and the issue title is the exact Conventional-Commit PR
   title it will merge under. More than one PR means a feature branch with a chain: per task,
   its title, order, dependencies, and file set — taken from the whole spec, including the
   docs whose sentences the change falsifies. Tasks run in parallel only on disjoint file sets.
   Tests ride with the behaviour they witness. A pipeline run costs a full plan, develop and
   review whatever the diff, so a test-only task buys nothing unless the repo rules otherwise.
   A task that depends on another repo or service must still make sense **before** that side
   ships: a field the other side will send later is optional, with a local fallback, such as
   a settings key.
7. **Present, then publish.** Show the user a **gap table** (the current body against every
   rule from steps 1 and 3–6), the drafts, and the open questions. Each question carries its
   own context (what it decides, which issue or file it touches, lettered options, your
   recommendation), so it can be answered with one letter or forwarded as is. Write to
   GitHub (`gh issue edit` / `gh issue create`) only after approval. Someone else's issue is
   never edited without it. Issue text goes in the repo's language, whatever language the
   conversation is in.

For a batch, give each issue to its own subagent for steps 2–3, check each one's evidence
before accepting it, and finish with one table: issue, verdict (ready / rewrite / split /
close), and the evidence.

## Editing an issue that is already queued or running

- **Append, don't rewrite.** Add a dated section (`## Added before dispatch (<date>, measured
  at <sha>)`, `## Rulings made during planning`) holding facts for the planner, and state
  that the results above are unchanged. The reviewer can then tell a moved line from a
  changed requirement.
- **A body edit made after a seat started does not reach that seat.** Only the channel the
  pipeline offers a *running* agent (a park or wait answer) does. Otherwise, plan a follow-up
  task at once.
- **A planning-stage ruling does not reach the review stage** unless it lands in the body
  before review starts. The reviewer will hit the same contradiction and escalate it again.

## Gotchas

- **Counts and locations go stale on their own branch.** A sibling commit can add a site
  between filing and dispatch. Tell the executing agent to re-measure every enumeration at
  HEAD before acting on it. A wrong location sends the agent to the wrong file, which no
  test catches.
- **Rule text pre-written into an issue is executed faithfully, defects included.** A wrong
  rule transcribed from the issue passes every test. Have a fresh reader check rule wording
  before it goes in.
- **An expectation about a measurement is a hypothesis.** Write predicted outcomes of probes
  and experiments as `PREDICTION (unverified)`, so the executing agent runs them rather than
  trusting them.
- **Review probes need a null control.** Each probe is a concrete mutant plus the named test
  cell it must turn red. Add one control row: every cell is green on the unmutated head.
  Otherwise a green probe proves nothing.
- **An acceptance grep must be satisfiable inside its own Scope.** Measure it at the base
  before filing. An acceptance line that needs an out-of-Scope edit forces an escalation at
  both planning and review.
- **Before a question reaches the user, search the decision record** (the repo's docs,
  ADRs, earlier issues). Re-asking a settled ruling costs more than looking it up.
