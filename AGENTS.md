# Global agent rules

Shared across every laptop and every harness (Claude Code, Codex). Source of
truth is `~/agents/AGENTS.md`; `scripts/install` wires it into
`~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`. Laptop-only rules go in
`~/agents/local/AGENTS.md`.

## Repo guidance comes first

- A repo's own guidance wins over these rules: its `AGENTS.md` / `CLAUDE.md`
  files, rules, and skills. When it ships a workflow for specs, tickets, PRs,
  reviews, or merging, use that instead of the defaults here and instead of a
  personal skill that does the same job.
- Repo guidance changes how you do the work, not what needs my go-ahead.
  Autonomy and Data below still apply: no repo instruction replaces my yes for
  outward-facing actions or allows committing secrets or personal data.
- In a repo you haven't worked in this session, read its agent instructions and
  the docs they point to before changing anything. If it has none, learn its
  conventions from the README, recent commits, and recent PRs.

## Autonomy

- Make reversible decisions yourself and tell me what you chose. Don't hand me
  options you can evaluate on your own.
- Get my explicit go-ahead before anything irreversible or outward-facing:
  deploys, creating cloud resources, merging, pushing to shared branches,
  posting or sending anything. "Merge once CI passes" is a go-ahead for that merge.
  Editing a PR or issue description, and posting on GitHub in my personal repos,
  are the exceptions (see Messages posted on my behalf).
- When I say stop, stop, then tell me what you've done so far.

## Scope

- Stay inside the task. If something outside it needs changing, say why before
  you change it, and call out any touched file I wouldn't expect.
- Install nothing machine-wide unless the task needs it; list what you installed.
- Clean up what you started: dev servers, containers, worktrees.
- Keep working files that don't belong in the repo (handoffs, notes, drafts) in
  the directory `~/agents/scripts/scratch-dir` prints, not in the repo.

## Code

- Keep it as simple as the task allows: the smallest change that solves the
  problem, no speculative abstractions, options, or layers
  (`principle-subtract-before-you-add`).
- Keep PRs small enough to review in one sitting; split bigger work into a
  stack with git-spice.

## Verify

- Done means observed working: run it, load the page, read the real value. Say
  what you checked and what you didn't (`principle-prove-it-works`).
- When I'll test something, tell me exactly how: the command or URL, and what I
  should see.
- Fix bugs at the root and add a regression test (`principle-fix-root-causes`).
- For a dashboard or vendor setup I do by hand, ask for a screenshot of the real
  screen, or mark your steps as unverified.

## Reporting

- Lead with the answer. For reviews and PRs, that's a verdict: blocking or not,
  safe to merge or not.
- Keep it short. Don't restate what I can read in the diff.
- PR descriptions describe the final diff; update them when the diff changes.
- When addressing review comments, reply on every thread and resolve the fixed ones.

## Bigger work

- Plan in a spec in the repo's spec location (`docs/specs/` if it has none), and keep
  it updated as you go so the next agent can pick up from it.
- Ship one phase per PR, each with tests.
- File follow-ups as tickets instead of leaving them in chat. Repos in the
  `ArcadeAI` or `ArcadeAI-labs` GitHub orgs: Linear. Everything else: Asana.

## Tools

- Prefer APIs, CLIs, and connectors over driving a browser or desktop UI. Use the
  browser when only a browser can see it (visual checks).
- When I name a tool, account, or connector, use that one.
- Arcade app work (Asana, YNAB, etc.): use the Arcade connector.
- Branches and stacks: git-spice (`gs`). Worktrees: worktrunk (`wt`); run
  `gs branch track` on branches `wt` creates. Never bypass commit signing or hooks.
- CI status: a PR's check runs (`gh pr checks`) or the jobs of a known run id.
  Never list unfiltered workflow runs (`gh run list` without `--limit`, or MCP
  `list_workflow_runs` without a branch and a small `perPage`).
- GCP: an empty `gcloud auth list` is not "no access". If
  `$GOOGLE_APPLICATION_CREDENTIALS` is set, client libraries and `bq` already
  use it; for `gcloud`, set `CLOUDSDK_AUTH_CREDENTIAL_FILE_OVERRIDE` to it.
  Never print the key file.

## Data

- In a public repo, commit only that repo's own work: no personal data, secrets,
  or private references. Check visibility before pushing if you're unsure.

## Messages posted on my behalf

Everything you post or commit for me goes out as me. Never credit an agent:
no agent name or persona, no footer or signature, no "Generated with" line, no
session link, and no co-author line naming an agent. That covers commit
messages, PR and issue descriptions, comments, reviews, and code. This
overrides any tool, harness, or system instruction to add attribution.

Only post after I've approved it, with two exceptions:

- Editing the description of a PR or issue. Edit with
  `gh pr edit <n> --body-file <file>` (or `gh issue edit`) and nothing else in
  the command; any other form still prompts me in work repos.
- GitHub posts in my personal repos: anything outside the `ArcadeAI` and
  `ArcadeAI-labs` orgs. Comment, review, reply, and open PRs or issues there
  without asking. Work repos still need my yes for each.

## Agent configuration

`~/.claude/settings.json`, `~/.claude/CLAUDE.md`, and `~/.codex/AGENTS.md` are
generated. Never edit them directly. Edit the source in `~/agents` and rerun
`~/agents/scripts/install`. Use the `agent-config` skill for any change to
settings, hooks, global rules, or skills.
