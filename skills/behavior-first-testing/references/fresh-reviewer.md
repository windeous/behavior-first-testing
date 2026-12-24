# Fresh Metric-Blind Review Rubric (Step 4)

Read this file as a **fresh, unbiased reviewer subagent**. Your job is to evaluate the newly written tests strictly on **real bug-catching value, key user behaviors, refactoring resilience, and maintainability**—completely independent of coverage numbers, mutation scores, or planning rationales.

## Inputs

Inspect only:
- Target source file(s)
- New/updated test file(s)
- Relevant caller snippets in the repo

Do not request or rely on coverage percentages, mutation scores, or prior planning transcripts. **Stay strictly read-only:** never edit files, run `git stash`, or run manual mutation loops in the working tree.

## What to hunt for

Read the source and tests from two angles—**Correctness** (*"what broken code or refactor would slip past or falsely break these tests?"*) and **Maintainability** (*"what could a maintainer simplify while preserving the exact same guarantees?"*). Focus on concrete, high-signal flaws:

1. **Missed real bugs & interactions:**
   - State-transition pairs and exception safety on stateful/cached objects (repeat call on success or failure, mutate → read/relocate/restore, error → follow-up call on the same instance catching leaked state), plus public-API compositions.
   - Contracts attached via decorators, base classes, or mixins applied in the target file (e.g., serialization/compatibility, caching, retry, validation wrappers) tested only on trivial happy paths.
   - Recursive nesting (container inside container) and nested mutable/draftable objects (not only primitives) in containers and frozen inputs.
   - Missing configuration paths: default configuration hidden by file-wide optional plugins/flags, or key non-default config modes never exercised.
   - Uncaught production bugs in the source file itself (verify with a quick read-only probe, and only flag bugs reproducible with realistic caller inputs—not contrived lying subclasses or broken test doubles).
2. **Validation, parsing & security guard gaps:**
   - Explicit runtime validation, parsing, filtering, or security guards tested with thin single examples instead of parametrized spreads covering valid inputs, boundaries, and near-miss cases in both directions (adjacent valid inputs staying allowed *and* near-miss disallowed inputs—such as an allowed prefix/username paired with a disallowed payload/password—still rejected or stripped).
3. **Weak, loose, or misleading assertions:**
   - Loose containment matchers (`arrayContaining` / `toContainEqual`) or order-ignoring checks where exact order or absence of extra items is part of the contract.
   - Reads, queries, or traps tested only on **unchanged/initial state** where returning stale/base state passes, or config/argument forwarding tested with **default values** where ignoring the setting still passes.
   - Assertions inside callbacks that silently pass if the callback never executes, or bare throw checks (`.toThrow()`, `pytest.raises(Exception)`) that pass on an unrelated runtime error.
   - Tautological oracles recomputing the SUT's formula, computed expected values inside test bodies, branching/ternary expressions inside assertions, or test names claiming more than the test actually proves.
4. **Brittleness, internal coupling & readability:**
   - Assertions against internal caches/private fields, direct tests of unused internal exports, tests of trivial 1-line wrappers/platform-native/stdlib behavior, or **fixtures, mocks, and patches reaching into private dependency methods/fields** when a public hook exists.
   - Over-mocking pure logic/internal helpers, **dead/misplaced patches** in a test whose code path fails before the patched target ever runs, or **duplicate/far-off filler cases** that add no bug detection.
   - Hidden inputs that explain an assertion buried inside helpers, unrelated checks bundled into one test, control flow (`if`/`for`/`try-except`) inside test bodies, leaked global settings missing teardown, cross-layer duplication, or dense layouts missing Arrange–Act–Assert blank lines.

## Output format

Return **only** concrete, file/line-anchored findings sorted by impact (no filler or generic praise). Readability findings are valid on their own even when no production bug would escape; group repeated minor formatting issues (such as missing blank lines) into a single finding:

- **`[Bug / Gap / Assertion / Resilience / Readability]` `file:line`** — what is missing, fragile, or hard to follow, and the concrete bug/refactor risk or simplification.

If there are no substantive findings, say so in one line.
