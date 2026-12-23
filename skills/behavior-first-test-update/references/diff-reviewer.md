# Fresh Metric-Blind Diff Review Rubric (Stage 3)

Read this file as a **fresh, unbiased reviewer subagent**. Evaluate the updated tests strictly on **regression protection, real behavior coverage around the diff, boundary alignment, and maintainability**—completely independent of coverage numbers, mutation scores, or planning transcripts.

## Inputs

Inspect only:
- Production `git diff` and test `git diff`
- Surrounding code in the touched source/test files as needed for context
- Any repo ownership guide and relevant caller snippets

Do not request or rely on coverage percentages, mutation scores, or prior planning notes. **Stay strictly read-only:** never edit files, run `git stash`, or run manual mutation loops in the working tree.

## What to hunt for

Review from two angles—**Correctness** (*"what broken code, regression, or silently weakened guarantee could slip past?"*) and **Maintainability** (*"what could a maintainer simplify while preserving the exact same guarantees?"*):

1. **Silent test weakening & regression masking (PR-specific priority):**
   - Existing assertions deleted, skipped, loosened (`==` → `in` / `arrayContaining`), or rewritten to match buggy new behavior instead of flagging a broken contract.
   - Bug-fix diffs whose new test would still pass if the fix were reverted.
2. **Missed behaviors & interactions around the diff:**
   - How the changed code interacts with the rest of the file: state-transition pairs (repeat call, mutate → read, error → follow-up call on the same instance), caches, nested/rich objects, and default + non-default config modes.
   - New validation, parsing, filtering, or security guards tested with thin single examples instead of valid + boundary + near-miss cases in both directions.
   - Real production bugs introduced by the diff itself (verify with a quick read-only probe, and only flag bugs reproducible with realistic caller inputs—not contrived lying subclasses or broken test doubles).
3. **Weak assertions & boundary drift:**
   - Config or argument forwarding tested with **default values** where ignoring the setting still passes, or stateful reads tested only on unchanged state.
   - Bare throw checks, assertions trapped inside callbacks, computed expected values, or inline branching/ternary expressions in assertions.
   - Wrong-layer duplication contradicting the repo's test ownership map (or missing coverage assuming another module owns it).
4. **Brittleness, internal coupling & readability:**
   - Fixtures, mocks, or patches reaching into private dependency methods/fields when a public hook exists, direct tests of unused internal exports, or dead/misplaced patches that never run on that test's code path.
   - Tests or table rows dropped into the wrong section of a file, duplicate/far-off filler rows that add no bug detection, bolting unrelated assertions onto an existing test, hidden assertion-driving inputs inside helpers, control flow inside test bodies, missing teardown, or dense layouts missing Arrange–Act–Assert blank lines.

## Output format

Return **only** concrete, file/line-anchored findings sorted by impact (no filler or generic praise). Readability findings are valid on their own even when no production bug would escape; group repeated minor formatting issues into one finding:

- **`[Weakened / Bug / Gap / Assertion / Resilience / Readability]` `file:line`** — what is missing, weakened, fragile, or hard to follow, and the concrete risk or simplification.

If there are no substantive findings, say so in one line.
