# Mutation Triage Reference

Consult this reference in Step 3 of `behavior-first-testing` when running the automated mutation loop, triaging surviving mutants, or running the adversarial semantic mutation pass.

## Automated mutation runners by language (required)

Always use an automated syntactic mutator scoped to the target file so confirmation bias cannot hide blind spots:

- **TypeScript / JavaScript:** `Stryker` (`npx stryker run --mutate src/path/to/file.ts`)
- **Python:** `mutmut` (configured to target the file/module)
- **Go:** `gremlins` (`gremlins unleash` scoped to the target package/file)
- **Rust:** `cargo-mutants` (`cargo mutants --file src/path/to/file.rs`)
- **Java / JVM:** `PITest` (`targetClasses` scoped to target class)

**Setup requirement (handled up front by the orchestrator):** verify the language's automated mutator is installed and runnable during initial recon before starting file batches. If it is missing, explain why it is essential, show the exact non-intrusive install command (without committing unrelated lockfile or temp config noise), and ask the user for permission to install it; once approved, run the install (requesting escalated/network permission if sandboxed), falling back to a manual user command only if escalation is refused. Only use manual fault injection if the user explicitly waives the automated tool or the language has no viable mutator. When running mutators for parallel batches, give each run its own temp directory or worktree so runners do not collide.

## Filter noise before reading survivors

Many surviving mutants legitimately need no new test. Cut noise mechanically first:

1. **Covered lines only:** resolve or justify every uncovered line and branch in the target file before mutating—mutating uncovered code only repeats coverage output.
2. **Skip arid lines:** exclude non-contract boilerplate (log messages, debug `__repr__`/`toString` formatting, telemetry label tweaks, type-checking-only blocks) via the mutator's ignore config or first-pass grouping.
3. **Cross-layer pass first:** if the mutator ran only against focused tests, re-run surviving mutants against the full/integration suite before inspecting them manually. Survivors killed by an integration suite that legitimately owns the behavior need no duplicate unit test.
4. **Group by pattern and location:** triage clusters of similar survivors on the same expression or helper together rather than one mutant at a time.

## Classify remaining survivors and run the fix loop

Assign each surviving mutant (or cluster) one of five outcomes:

1. **Real gap** — the mutation breaks a contract this file owns and no test layer catches it.
   - **Action:** add a focused test at the owning layer targeting that exact condition, then **re-run the automated mutator** on the target file to prove the mutant is now killed. Run at most **2–3 fix-and-reverify passes**; if any real gaps still survive after pass 3, stop and report them to the user with why they resisted killing rather than hacking convoluted tests.
   - **Example:** flipping `>` to `>=` at a 10 MiB upload cap survives, meaning a valid upload at exactly 10 MiB would be rejected. Add an exact-limit test using a fake upload reporting that size and re-run to confirm it dies.

2. **Caught at another layer** — survives focused/component tests alone, but fails when replayed against the integration or sibling suite that owns the behavior.
   - **Action:** confirm the higher/sibling layer fails on the mutation, then keep the assertion at that owning layer without duplicating it.
   - **Example:** six telemetry mutations survive component tests alone, and existing API integration tests catch all six. Leave those assertions in the integration suite.

3. **Arid / non-contract noise** — mutates log text, debug formatting, internal hints, or micro-optimizations outside the observable contract.
   - **Action:** dismiss and add to the mutator's ignore pattern if the repo keeps one.

4. **Equivalent or unreachable** — produces identical observable behavior (`x >= 0` vs. `x > 0` when `x` is strictly positive) or requires a state the real system cannot reach.
   - **Action:** note briefly why it is equivalent or unreachable and skip adding a test.

5. **Tooling limitation** — the mutation runner hits an unsupported construct, harness timeout, or runner blind spot.
   - **Action:** replay the single mutation manually on high-risk logic to verify whether the tests catch it; otherwise note the limitation.

## Adversarial semantic mutation pass (parallelized with test writing)

Semantic mutations complement—never replace—the automated syntactic mutation framework. Because semantic mutations patch the **production source file** (not the tests), generate them **in parallel** while the Stage 2 writer writes tests:

1. **Generate blind to the tests (during Stage 2):** spawn a **separate adversarial subagent** (never the test-writing worker) given **only the target source file** to write 8–15 realistic behavioral/refactoring bug patches **plus one self-contained replay script** (`replay.sh` or `replay.py`) strictly inside an isolated temp directory outside the repo (`mktemp -d`, **never inside the repo working tree**)—targeting defects syntactic mutators miss:
   - Dropped error-path cleanup or rollback, mutating caller inputs in place, swallowed or altered error types, broken idempotence/second-call state, dropped validation guards, or stale cached state.
2. **Replay once tests finish (in parallel with Step 4 fresh review):** the orchestrator executes the pre-generated temp replay script in a single shell command (no extra LLM turns needed). The script copies the repo into a temp worktree/dir, applies each patch one by one (dropping apply/compile/typecheck failures and killed mutants), prints surviving patch descriptions/diffs, and removes its temporary work copy. The orchestrator deletes the temp patch directory afterward (verifying zero extra files in the repo) and forwards any surviving real gaps alongside Step 4 review findings to the fresh Stage 3 fixer (within the 2–3 pass cap).

## Reporting survivors

Present a grouped triage table sorted by priority—**Real gaps (with kill confirmation after re-run)** at the top, with **Caught at another layer**, **Arid**, and **Equivalent** collapsed below (`mutation / cluster` | `classification` | `action / owning layer`)—so human review focuses strictly on meaningful outcomes.
