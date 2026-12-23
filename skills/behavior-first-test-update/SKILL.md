---
name: behavior-first-test-update
description: Lightweight behavior-first testing workflow for keeping tests strong after a feature, bugfix, or refactor diff (PR or branch changes). Inspects the diff and repo test ownership map, prevents silent test weakening, verifies changed code with revert checks and diff-scoped automated mutation testing, and runs a fresh metric-blind diff review. Use after implementing changes, before opening a PR, or when delegating test updates for a git diff.
---

# Behavior-First Test Update (Diff / PR Mode)

Keep test quality high on day-two changes without re-running a full-file overhaul. Shrink the **scope** to the change while keeping the **rigor**: **diff & ownership check** → **targeted updates & diff-scoped mutations** → **fresh metric-blind diff review**.

**Default rule — never edit production code without explicit user confirmation:** only edit test files (and clean up an existing `known-issues.md` entry if the diff resolves it). If the production diff appears buggy or breaks an existing contract, report it clearly instead of editing production code, creating a new `known-issues.md` inside `tests/`, or weakening tests to pass.

If a touched file has **no meaningful test suite yet** (or the diff introduces a brand-new module from scratch), tell the user and use `behavior-first-testing` for that file instead.

## Stage 0. Diff scope, ownership context, and mutator check

Batch initial recon into 1–2 commands so you don't burn turns on single-command lookups:

1. Inspect the active change (`git diff`, staged changes, or `<base>...HEAD`) to list touched production files, touched test files, and the stated intent/requirements (from the user prompt, commit messages, or PR context).
2. Check nearby test organization so tests stay in the right layer. If the repo has a test ownership map (`tests/README.md` or `TESTING.md`), follow it and pass it to the reviewer.
3. Check whether a native diff-scoped automated mutation runner (`Stryker --since`, `cargo-mutants --in-diff`, `gremlins --diff`) is available—or an automated mutator (`mutmut`, `PITest`) if the diff is large. If a required runner is missing, ask permission to install it cleanly.

**Done when:** touched production/test files, stated requirements, ownership boundaries, and mutation tooling availability are confirmed.

## Stage 1. Context check and ambiguity gate

Read [`references/diff-worker.md`](references/diff-worker.md) (or dispatch one fresh worker per independent touched module for large multi-file PRs, passing the requirements, diff, and any ownership guide).

1. **Start from the diff and read only the surrounding context you need** (touched functions/classes, callers, and relevant test sections)—avoid dumping huge unrelated files into context.
2. Identify: (a) new or changed behaviors owned by each touched file, (b) any existing tests broken or touched by the diff (distinguishing legitimate contract updates from accidental regressions), and (c) any bugs spotted in the new production diff.
3. **Only pause for user decisions when needed:** if requirements are clear, no existing contract is unexpectedly broken, and no production bug is spotted in the diff, proceed straight to Stage 2. Pause with crisp plain-English **A / B / C** choices (and concrete examples) if a diff behavior is ambiguous, conflicts with an existing test, or introduces a suspected bug.

**Done when:** changed behaviors, affected existing tests, and any ambiguities or suspected diff bugs are resolved.

## Stage 2. Targeted test updates and diff-scoped verification

Follow [`references/diff-worker.md`](references/diff-worker.md) and [`references/diff-mutation.md`](references/diff-mutation.md):

1. Update or add focused tests at the owning layer—placing new tests or table rows in the matching existing section of the file and making sure every added case catches a distinct risk (no duplicate/far-off filler rows or direct tests of unused internal exports). Never weaken, loosen, or delete an existing assertion just to make CI green.
2. **Bug-fix proof:** if the diff fixes a bug, confirm in an isolated temp copy/worktree that at least one new or updated test **fails** when the fix is reverted.
3. Run verification in one batched command where practical: affected tests (normal + shuffled order), coverage on the changed code, linter, and typechecker (updating obsolete test-config warning ignores when fixed). Stay scoped to affected tests—never spend turns installing unrelated optional dependencies just to run the whole repo suite.
4. Run the **automated syntactic mutator** when the tool supports native diff scoping (`Stryker --since`, `cargo-mutants --in-diff`, `gremlins --diff`) or when the diff is genuinely large—capped at 2–3 fix passes. Do **not** build custom mutation harnesses or run a separate LLM semantic-mutation subagent.
5. Remove or update any *existing* `known-issues.md` entry resolved by the diff. Report newly introduced PR bugs in your summary (do not create a new `known-issues.md` under `tests/`).

**Done when:** affected suites/shuffle/lint/typecheck pass, changed branches are covered or justified, bug-fix revert check passes (when applicable), automated diff mutations (when applicable) are clean, and no temp artifacts remain.

## Stage 3. Fresh metric-blind diff review and wrap-up

1. Spawn a brand-new, **read-only diff reviewer subagent** instructed to read [`references/diff-reviewer.md`](references/diff-reviewer.md). Pass **only unbiased inputs**: production diff, test diff, touched file paths, and any ownership guide—omit coverage numbers, mutation scores, and planning transcripts.
2. Verify valid findings against the code and apply fixes—including valid placement, deduplication, and readability simplifications even when no bug would escape—then run one batched **scoped re-verification** command (affected tests + shuffle + coverage + lint/typecheck). Stay scoped to affected tests—do not chase full-repo runs or install unrelated optional dependencies just to run unrelated suites.
3. Return a concise summary: tests added/updated, bug-fix revert check, mutation results (if run), accepted/dismissed review findings, and any suspected bugs spotted in the diff.

**Done when:** fresh diff review is triaged and re-verified, suites pass, no unapproved production edits exist, and the working tree is clean of temp artifacts.
