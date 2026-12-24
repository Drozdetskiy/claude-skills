<!--
Default skeleton for a pipeline-dispatched issue, used when the repo has no house format.
Where the repo has one, keep its section order and heading spellings and borrow only what it lacks.
Title: the exact Conventional-Commit PR title this task merges under,
e.g. `feat(runner): give each runner its own settings file`.
-->

<One paragraph: who cannot do what today, or what breaks, told as a concrete scenario. No mechanism.>

_Filed <YYYY-MM-DD>. **Owner ruling, <date>:** <the ruling that shapes this task, if any>. Lands on <feature branch / tracker issue>. This body is the whole spec; the planner owns how._

## Why (measured at `<branch>` `<sha>`)
- **<What is true today>.** `path/to/file.py:120-140` (`function_name`) <does X>, so <consequence>.
- **<The missing channel or the wrong behaviour>.** `path/to/other.py:80` <evidence>.

## Expected result
1. **<An outcome the operator, user or caller can observe>,** stated so a test can check it.
2. **Refused <when>, naming <the key / path / value>:**
   - <case>;
   - <case>.

   There is never a silent <fallback / precedence>.
3. **With the feature unused, behaviour is byte-identical to today's.**

## Decisions taken in this spec
- **<Decision>** (<who>, <date>). <Why: the edge it guards, so the implementer does not "simplify" it away.>
- **Out of scope:** <what a helpful implementer would reach for, and where it is tracked>.

## Scope
- **May touch:** <files / dirs>; their tests; <the docs whose sentences this change makes false>.
- **Stay out of:** <contracts, fixtures, the files of sibling tasks running in parallel>.

## Acceptance
- **<Name> cell:** <scenario> → <Expected 1>.
- **A refusal cell per case in Expected 2,** each naming <what the message names>.
- **A default cell:** <feature unused> → byte-identical to today's.
- `<lint>`, `<typecheck>` and `<test>` are green. <!-- only commands that exist in this repo -->

## How to run this task
- **Done when:** the cells above are green, <the docs show X>, and `<lint>`, `<typecheck>` and `<test>` are green.
- **Keep a checklist.** Keep a file outside the repository listing the Expected result items and the Acceptance lines. Tick each one as it lands, and add anything new you find.
- **When to stop.** Keep going when a step needs no ruling. Escalate only when you cannot continue without one: <a fix that needs a file outside Scope, or a contradiction in this spec>. Stop before anything destructive: deleting data, force-pushing, or changing anything outside this repository.
- **Open the PR with what is left for the owner:** anything you left undecided or want approved, before the change summary.
- **Mark what you could not confirm.** In the PR, mark anything you could not confirm and say where you looked.
- **The review.** List only problems you would block the merge for, each with file:line, why it is wrong, and how to show it fails.

## Review probes (mandatory)
Every prediction is **PREDICTION (unverified)**. Run each named cell alone, by its node id.
1. **<Defect name>.** <The smallest wrong change, e.g. drop the file's settings from the argv>. Command: <the cell>. Predicted: red.
2. **<Defect name>.** <Mutant>. Command: <the cell>. Predicted: red.
3. **Null control.** Every cell is green on the unmutated head.

<!--
Append-only sections, added after filing (never rewrite the results above):
## Added before dispatch (<date>, measured at `<branch>` `<sha>`)
These are facts for the planner. The results above are unchanged.
## Rulings made during planning / review (<who>, <date>)
-->
