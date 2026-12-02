---
name: deep-code-review
description: "Review a change by running the inputs its tests never tried, on top of a lean review and a second model. Use for /deep-code-review, deep review, try to break this, or when earlier reviews came back clean."
disable-model-invocation: true
license: MIT
metadata:
  source: original
---

# Deep code review

A review that confirms the author's tests can still miss the bug. This skill
maps the change, runs the cases those tests never tried, and has the other
provider attack the same cases.

It uses three skills and adds the part they don't require:

- `lean-pr-review` for the exact diff, the concern map, and the verdict.
- `blast-radius` for the proof bar: run the real code and paste the output.
- `autoreview` for the second model, aimed at those cases.

Stop after the verdict. Rating merge risk is `merge-risk`. Posting, fixing, and
merging are `review-loop` and `land-pr`, and only when the user asks.

Review only. Do not edit the author's code, push, merge, or comment without an
explicit go-ahead for that action. Put probe scripts in the directory
`~/agents/scripts/scratch-dir` prints, not in the repo.

## 1. Establish the change

Follow `lean-pr-review` step 1. Use the PR's real base and head, the full diff,
and the checks for that head. A missing part of the diff makes the review
Incomplete.

Read the tests that cover the change. For each concern, list the inputs they
already assert. That list is the coverage you already have. The next step is
everything else.

A docs-only change has nothing to run. Say so and stop.

## 2. Map concerns

Follow `lean-pr-review` step 2, in a few lines. Every changed behavior needs a
case, including a file that looks like wiring. Do the design pass only when a
design choice is what lets a case through.

Work straight through. Do not pause between concerns.

## 3. Break it

For each concern, derive cases the tests do not cover and run every case this
diff can reach. Skip one only by naming why this diff cannot reach it.

| The diff does this | Run this |
|---|---|
| A check accepts a shape: prefix, regex, enum, YAML, date, URL | The near-misses of that shape: an extra slash, a backslash, quotes, a trailing comment, surrounding whitespace, a missing timezone, percent-encoding. `//evil.example` and `/\evil.example` both start with `/`. |
| That check is the only gate before publish (auto-merge, user content, a path CI skips) | The same near-misses. A value that gets through is a blocking finding. |
| Some other tool already ignores a shape (link scan, path filter, snapshot, analytics) | The new artifact, in the shape that tool ignores. Read the new code and the old skip together. |
| Tests always change a whole record | One untouched field: dates only, a single list item, a comment on the line. |
| A clock, visibility, or a script that runs once decides the behavior | Advance the clock past the boundary, then make the page visible again. |
| Layout places a control somewhere other than its source order | Focus order, reading order, and accessible name on the rendered page. Tab follows the DOM. |

Run the real function, script, or page. Paste the command and the output. A
writeup is not a result. Prove the fact these cases depend on, following
`blast-radius`. Proving the invariant the tests already lock does not clear
the concern.

When a preview or browser is available, open the page and press Tab for the
layout row. A story or a unit test of the markup is the source order.

When you cannot run a case, name the smallest command that would decide it.
That concern cannot come back clean.

## 4. Second model, same cases

`autoreview` is user-invoked. Run its script yourself, in the background if the
harness supports it:

```bash
~/agents/skills/autoreview/scripts/autoreview --focus "<the cases, the inputs, and what you could not run>"
```

Pass the cases and the inputs. Leave out your conclusion about whether they
are safe. Then follow the "After the review" steps in
`~/agents/skills/autoreview/SKILL.md`: verify each finding against the code,
and reproduce it when that is cheap. Do not rerun to fish for a clean result.

If the reviewer CLI is missing, say which one and continue with the cases you
ran.

## 5. Verdict

Use `lean-pr-review`'s verdicts, tied to the reviewed head:

- **Changes needed.** A case failed, or a second-model finding reproduced.
- **No blocking findings.** Every reachable case was run and held, and the
  second model was checked. Name the commands.
- **Incomplete.** A reachable case was not run, or the second model did not
  run and nothing has failed yet. A review that only re-checked the author's
  tests is Incomplete.

Lead with the verdict and the head SHA. Then the cases (input, command,
output, result), the findings with file:line, and what you did not run.

Save notes in the scratch directory. Do not post them.
