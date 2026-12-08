---
name: which
description: "Router over Alex's personal skills: given what the user is trying to do, name the skill or chain of skills that fits and hand back the exact prompt to type. Use for /which, 'which skill', 'what should I use for', or 'where do I start'."
disable-model-invocation: true
license: MIT
metadata:
  source: https://github.com/mattpocock/skills/tree/main/skills/engineering/ask-matt
---

# Which

Find out what the user is trying to do, then point at the skill (or chain) that
fits. Don't do the work yourself. If the goal is unclear, ask one question first.

Reply with: the skill or chain, one sentence on why, and a ready-to-type prompt
such as `/diagnose the export job times out on accounts with >10k rows`. If
nothing fits, say so; don't stretch a skill to cover it.

## Map

**Starting and stopping a session**
- `pickup`: resume work; reads the last handoff, git state, PR and CI.
- `handoff`: stop cleanly; writes a handoff to scratch for the next session.
- `ketchup`: plain-words catch-up on what happened in this chat since you last looked.

**Understanding code**
- `how`: how a subsystem works, at onboarding depth.
- `why`: why it was built this way; digs through git, tickets, docs, chat.
- `teach`: walk me through it until I actually understand it; runs `how` and `why`, explains plainly.
- `bro`: ELI5. Restate the last message with no jargon, or `/bro <topic>` to explain a topic from scratch.
- `socratic-tutor`: learn a topic for real; quizzes you one question at a time to mastery, with a skill map and spaced review. `teach` explains; this makes you answer.
- `blast-radius`: what a small-looking change could break elsewhere, proven by running code.
- `statechart`: model a flow or protocol in TLA+, check its rules, and draw it as a Mermaid statechart with the shortest path to each bug.

**Planning**
- `in-your-own-words`: play back the goal and the problem in your own words, then wait. On a confirm, point at the next skill.
- `sharpen`: make a task deeper, not bigger; rewrites the prompt the way a top professional would ask it.
- `grill`: stress-test a vague plan until every decision is pinned down.
- `to-spec`: turn the conversation into a spec on the tracker.
- `to-tickets`: break a spec or plan into vertical-slice tickets with dependencies.

**Building and fixing**
- `tdd`: build or fix test-first in red-green slices.
- `diagnose`: hard bugs and perf regressions: reproduce, minimise, hypothesise, instrument, fix.
- Principles the agent applies on its own: `principle-fix-root-causes`,
  `principle-prove-it-works`, `principle-subtract-before-you-add`.

**Reviewing and shipping**
- `merge-risk`: quick low/medium/high risk rating for a PR, with the gaps behind it; use it to pick which PRs need a closer look.
- `lean-pr-review`: walk a PR by concern, separate design advice from bugs, and give a verdict at the reviewed head.
- `deep-code-review`: lean review, then run the inputs the tests never tried, then the other model on those same cases.
- `autoreview`: independent review by the other provider (Claude to Codex or back).
- `review-loop`: autoreview before pushing, then Cursor's PR review: fix, reply on and resolve every thread, for up to two rounds.
- `land-pr`: rebase, full check gate, merge, verify MERGED.

The `reviewer` agent is not a slash-command workflow: explicitly request it only
for a read-only assessment of supplied requirements, exact revisions, and a raw
patch. Use `lean-pr-review` for the PR walkthrough, `deep-code-review` when that
walkthrough has to try to break the change, and `autoreview` for the other
provider's independent review. See [role handoffs](../../docs/agents.md#reviewer).

**Improving the setup**
- `retro`: after a session, propose improvements to rules, checks, and skills.
- `capture-learnings`: turn review feedback and corrections into durable rules.
- `agent-config`: change settings, hooks, global rules, or skills in `~/agents`.

**Writing**
- `meaning-first`: draft or revise prose (emails, memos, posts) so it reads clearly and not like an LLM.
- `avoid-ai-writing`: audit existing text for AI-isms against a detailed catalog; flag only, rewrite, or edit a file in place.

## Common chains

| Situation | Chain |
|---|---|
| Fuzzy idea to shipped feature | `grill` → `to-spec` → `to-tickets` → `tdd` per ticket → `review-loop` → `land-pr` |
| Bug report | `diagnose` → `review-loop` → `land-pr` |
| "Walk me through this PR" | `lean-pr-review`; add `autoreview` when you want an independent second opinion |
| "Try to break this" / earlier reviews came back clean | `deep-code-review` |
| A pile of PRs, which need me? | `merge-risk` on each, then `lean-pr-review` on the high ones |
| "Is this small change safe?" | `blast-radius`, then `autoreview` for a second opinion |
| Changing unfamiliar code | `how` → `why` → then build |
| "I don't get it" | `teach` for depth, `bro` for ELI5 |
| "I want to actually learn X" | `socratic-tutor` |
| "Play back what you think I want" | `in-your-own-words` → `grill`, `diagnose`, or `tdd` |
| End of day / switching laptops | `handoff`, then `pickup` in the next session |
| Reviewer left lots of comments | `review-loop`, then `capture-learnings` |
| The agent keeps making the same mistake | `retro` or `capture-learnings`, then `agent-config` to apply |
