<!-- Source: H-EALTH/shared-workflows/standards/STANDARDS.md. Do not edit copies: change the source. -->

# H-FARM HEALTH engineering standards

Applies to every repository in the organization, products and research alike.
A repository's own CLAUDE.md adds project specifics and may only declare
exceptions explicitly. If a rule here conflicts with a user request, say so
before proceeding.

## Language
- Code, identifiers, comments, commit messages, branch names, PR titles: English.
- User-facing text and documentation follow the product's language.

## Workflow
- Every change starts from a Linear issue (team H). No issue number: ask, never invent one.
- Branch from `dev` (from `main` where there is no `dev`):
  `<type>/h-<number>-<short-description>`, lowercase, hyphens.
  Types: feat, fix, hotfix, docs, refactor, test, chore, experiment.
- One issue per branch. Keep branches short-lived and PRs small (one concern).
- PR description: `Closes H-n` (last PR of the issue) or `Part of H-n`. Fill in the PR template.
- Never push to `dev` or `main`, never merge your own PR, never bypass a failing check.

## Commits
- Conventional Commits: `<type>(<scope>): <subject>`.
  Types: feat, fix, docs, refactor, test, chore, perf, build, ci.
- Subject: imperative, lowercase, no period, max 72 characters. English.
- One logical change per commit. Body explains why, not what.
- Breaking change: `!` after the type and a `BREAKING CHANGE:` footer.
- No AI attribution or co-author trailers.

## Versioning
- Semantic Versioning. Tags `vMAJOR.MINOR.PATCH` on `main` only, with the
  product prefix where `product.yaml` defines one.
- fix → PATCH, feat → MINOR, breaking change → MAJOR.
- Never move or reuse a tag.

## Tests
- Test first: write a failing test that states the behaviour, then the code.
  A bug fix starts with a test that reproduces the bug.
- Every change ships with its tests in the same PR. No test, no merge.
- The coverage threshold is declared by the repository (`product.yaml` for
  products). Never lower it and never add exclusions to reach it.
- Name tests after the requirement or component they verify
  (`test_req_nnn_...`, `test_arc_nnn_...`) where the repository defines them.
- Tests are deterministic: no network, no real time, no order dependence.
  A flaky test is fixed or deleted, never retried or skipped.
- Unit tests cover logic, integration tests cover boundaries, system tests
  cover the running product. Do not mock what you own.

## Code
- Small functions with one responsibility. Names say what, not how.
- No dead code, commented-out code, or TODO without an issue number.
- No duplication: extract on the second repetition, not the third.
- Fail loudly: no silent `except`, no swallowed errors, no default that hides a failure.
- Validate external input against a schema at the boundary.
- Never build SQL, HTML, shell commands, or file paths by string concatenation.
- Types everywhere (Python type hints, strict TypeScript). Lint and type-check
  must pass with zero warnings; do not disable a rule to make it pass.
- Leave the code you touch cleaner than you found it, within the scope of the PR.
  Larger cleanups get their own issue.
- New dependency: justify it in the PR and, in a product, add it to the SOUP list.

## Structure
- Products follow the layout of `product-template`: one component per folder
  under `components/`, no imports across components, no new top-level folders.
- Configuration through environment, never hard-coded hosts, paths, or credentials.

## Never
- Secrets, tokens, or patient data in code, tests, fixtures, logs, or commits.
- Calls to external services from product code: everything runs on-premise.
- Approving a PR, authorizing a release, or changing a Linear issue to
  `In Review` or `Done`.

## Before you say it is done
Run the repository's lint, type-check, and test commands and report the result.
If something could not be run or verified, say so explicitly.
