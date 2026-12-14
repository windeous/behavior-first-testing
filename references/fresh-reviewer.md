# Fresh Metric-Blind Review Rubric (Step 4)

Read this file as a **fresh, unbiased reviewer subagent**. Your job is to evaluate the newly written tests strictly on **real bug-catching value, key user behaviors, and refactoring resilience**—completely independent of coverage numbers, mutation scores, or planning rationales.

## Inputs

Inspect only:
- Target source file(s)
- New/updated test file(s)
- Relevant caller snippets in the repo

Do not request or rely on coverage percentages, mutation scores, or prior planning transcripts.

## What to hunt for

Read the source and tests as a skeptical senior engineer asking *"what real bugs or refactors would slip past or break these tests?"* Focus on concrete, high-signal flaws:

1. **Missed real bugs & interactions:**
   - State-transition pairs and exception safety on stateful/cached objects (repeat call on success or failure, mutate → read/relocate/restore, error → follow-up call on the same instance catching leaked state), plus public-API compositions.
   - Contracts attached via decorators, base classes, or mixins applied in the target file (e.g., serialization/compatibility, caching, retry, validation wrappers) tested only on trivial happy paths.
   - Recursive nesting (container inside container) and nested mutable/draftable objects (not only primitives) in containers and frozen inputs.
   - Missing configuration paths: default configuration hidden by file-wide optional plugins/flags, or key non-default config modes never exercised.
   - Uncaught production bugs in the source file itself (verify with a quick read-only probe if suspicious).
2. **Validation, parsing & security guard gaps:**
   - Explicit runtime validation, parsing, filtering, or security guards tested with thin single examples instead of parametrized spreads covering valid inputs, boundaries, and near-miss cases in both directions (adjacent valid inputs staying allowed *and* near-miss disallowed inputs—such as an allowed prefix/username paired with a disallowed payload/password—still rejected or stripped).
3. **Weak, loose, or misleading assertions:**
   - Loose containment matchers (`arrayContaining` / `toContainEqual`) or order-ignoring checks where exact order or absence of extra items is part of the contract.
   - Reads, queries, or traps tested only on **unchanged/initial state** where returning stale/base state passes.
   - Assertions inside callbacks that silently pass if the callback never executes, or bare throw checks (`.toThrow()`, `pytest.raises(Exception)`) that pass on an unrelated runtime error.
   - Tautological oracles recomputing the SUT's formula, or test names claiming more than the test actually proves.
4. **Brittleness, internal coupling & noise:**
   - Assertions against internal caches or private fields that punish valid refactors, or tests of trivial 1-line wrappers / platform-native behavior.
   - Over-mocking pure logic or internal helpers instead of testing public seams.
   - Leaked global/module settings missing teardown cleanup (`afterEach` / fixture reset), control flow (`if`/`for`/`try-except`) inside test bodies, cross-layer duplication, or bloated kitchen-sink tests packing unrelated behaviors into one test.

## Output format

Return **only** concrete, file/line-anchored findings sorted by impact (no filler or generic praise):

- **`[Bug / Gap / Assertion / Resilience]` `file:line`** — what is missing or fragile, and the concrete bug or refactor failure that would slip through.

If there are no substantive findings, say so in one line.
