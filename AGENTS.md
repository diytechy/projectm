# AGENTS.md

The operating brief for an agent session in projectm.

<!-- BEGIN shared-rules -->
## Shared rules for every household repo

<!-- Copied from HomeHub docs/AGENT_SHARED_RULES.md by
scripts/registry/sync_agent_rules.py. Change the rules there, not here. -->

These rules are the same in every repo the Owner keeps, so a session started
from any repo's top folder works the same way and points back to HomeHub, the
household's private coordination repo. On branches, where work is tracked,
tests and review, this section wins over anything older elsewhere in this
guide; in a fork, the upstream's guidance still governs code style and
contributions.

**This repo:** projectm. Open items: HomeHub's work ledger. Requirement spine: none of its own; it is a fork. Development branch: `master`.

### Branches

- **The development branch** is `dev` in every repo the Owner keeps (the
  Owner, 2026-12-04); a fork uses the branch this repo's line above names.
  All work comes back to it: it is where changes are integrated and tested
  before anything reaches `main`. Feature branches are optional. A repo that
  runs the ai-template kit names `dev` as its trunk (`docs/process.toml`
  `[policies] trunk`), so its generated views are refreshed and checked there.
- **Local agent runs** (the Codex queue on the Owner's computer) build on
  their provider's online branch with `dev` merged in first, and the work is
  merged back into `dev` once its cross-family review is clean.
- **Cloud sessions** (Claude Code on the web, Claude Duet, and other
  providers' hosted agents) work on their provider's online branch,
  `<provider>_online` (`claude_online` for Claude). Before starting, merge any
  changes from `origin/dev` into it. Commit there and push the
  online branch, so the work is reachable away from the Owner's computer.
  Never push the development branch or `main`, and open no pull request unless
  the Owner asks.
- **Local sessions** (on the Owner's own computer) work on the development
  branch (`dev`, or the branch a fork's line above names) and merge `main`
  into it when `main` has something new. When an online branch holds changes
  the development branch does not have yet, ask the Owner whether to take them
  before merging. Local sessions commit, and push the development branch once
  the cross-family review is clean (the Owner, 2026-12-05). In a public repo
  (projectm, systemless, sure), check that the privacy hooks are on before
  committing or pushing: `git config core.hooksPath` names the folder that
  HomeHub's `scripts/privacy/public-repo-hooks/README.md` gives for that repo,
  and that folder holds the hooks (git skips a missing hook silently). They
  block a commit or push when the scanner finds private or secret information.

### Where the work is tracked

- **Open items and planned work live in HomeHub:** Owner decisions in
  `docs/requirements/open-items.toml`, and every other item as one file in
  `docs/work/`. HomeHub is the one list of what is still queued, so a repo
  keeps no TODO list, backlog or open-items file of its own. File new work
  there by HomeHub's AGENTS.md; a session that cannot reach HomeHub names the
  item in its report so a HomeHub session files it.
- **The exceptions** are the repos whose row in HomeHub's
  `docs/requirements/objectives.toml` says `ledger = "own"`. They keep their
  own ledger, and HomeHub links to it.
- **The objective** each repo serves is in its README under the `vision`
  anchor (forks excepted), and HomeHub's objectives registry links there.

### Requirements and tests

- **The spine is the source of truth, not the tests.** A repo with a
  requirement spine keeps it current as the ai-template kit describes
  (`project-trajectory/PROCESS.md`): change the requirement first, then the
  code and the tests that trace to it.
- **Tests follow the user.** Test cases check what the user expects: walk
  through the app as a user would, through its failure modes, and verify the
  core behaviour. Low-level unit tests are welcome where they catch small
  defects, but the user's path comes first.
- **Tests can go.** Delete or refactor test cases whenever that helps
  long-term maintenance, as long as every requirement stays covered.

### Review

- **Every change gets a cross-family review** before it is pushed or handed
  over: a CLI agent of a different model family from the author, at low
  effort: Claude (Opus 5.5), agy (Neon) or Codex (Sol 6.2), whichever is
  available. Record the reviewer and what changed because of the review in the
  commit message or the repo's status log. If no other family is available,
  say so and record which review ran instead.
<!-- END shared-rules -->

