# Diff-Scoped Mutation Reference

Consult this reference during Stage 2 of `behavior-first-test-update` to keep mutation checks fast on PR diffs.

## When to run automated mutation testing

- **Native diff-scoped runners (run on every PR):** use directly in an isolated temp copy/worktree when the language tool supports diff scoping out of the box:
  - **TypeScript / JavaScript (`Stryker`):** `npx stryker run --since <base>` (or `--mutate src/file.ts:40-95`).
  - **Rust (`cargo-mutants`):** `cargo mutants --in-diff <diff-file>`.
  - **Go (`gremlins`):** `gremlins unleash --diff <base>` scoped to touched packages.
- **Runners without native diff scoping (`mutmut`, `PITest`):** **skip on normal/small PRs**—rely on the bug-fix revert check, changed-branch coverage, and fresh diff review instead. Only run `mutmut`/`PITest` when the PR makes a **large change** to a module (e.g., substantial new logic or major rewrite of a file). Never spend turns reverse-engineering mutator internals or writing custom mutation harnesses from scratch.
- **No custom LLM semantic-mutation pass:** do not spawn a separate semantic-mutation subagent in diff mode (reserve that for whole-file `behavior-first-testing` baselines).

## Triage surviving mutants (when run)

1. **Changed & covered lines only:** cover or justify every changed branch before mutating. Ignore mutants outside the diff unless they directly expose a broken interaction with the change.
2. **Filter arid noise:** dismiss non-contract boilerplate (log messages, debug formatting, type-checking-only blocks) and group clusters of similar survivors on the same expression.
3. **Classify and fix (capped at 2–3 passes):**
   - **Real gap:** add a focused test (or table row) at the owning layer and re-run on the affected area to confirm it dies. Stop after pass 3 and escalate stubborn survivors rather than hacking brittle tests.
   - **Caught at another layer:** confirm the owning integration/sibling suite kills it; don't duplicate.
   - **Arid / Equivalent / Unreachable:** note briefly and skip.
