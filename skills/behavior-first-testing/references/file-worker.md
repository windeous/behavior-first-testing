# Per-File Worker Playbook (Steps 1–3)

Read this file when executing Step 1 (triage), Steps 2–3 (writing & mutation loop), or Stage 3 post-review fixes for a single target source file—either as a fresh stage worker subagent or directly in single-file mode. For mutation-runner setup, noise filtering, survivor classification, and semantic mutations, read [`mutation-triage.md`](mutation-triage.md).

## Step 1. Inspect the file and prepare human-readable triage

1. **Draft from the source, callers, and applied wrappers first.** Read the target source file, its actual callers in the repo, and **any decorators, base classes, or mixins applied to classes or functions in the file** (e.g., serialization/pickle compatibility, caching, retry, validation wrappers) before consulting any existing test file. Incorporate any queued **cross-file handoffs** assigned to this file. Sweep the file top-to-bottom **internally** so every function, branch, and helper is accounted for—keep line-range mapping as an internal checklist rather than outputting a separate map to the user.
2. **Hunt beyond isolated single-method branches.** Actively look where real bugs hide:
   - **Parsing, validation, filtering & security guards (parametrized coverage):** treat explicit runtime validation, parsing, filtering, and security checks (e.g., prototype-pollution, credential stripping, untyped inputs) as real contracts even when static types disallow them. Plan compact **parametrized test tables** covering a thorough spread of valid cases, boundaries (`N-1 / N / N+1`, empty/null/malformed), and near-miss invalid cases in both directions (an adjacent valid input that must stay allowed *and* a near-miss disallowed input—such as an allowed prefix/username combined with a disallowed payload/password—that must still be rejected or stripped).
   - **State-transition pairs & chained interactions:** on stateful or cached objects, go beyond single-call tests on fresh instances—cover **operation pairs on the same instance** (repeat call on both success and failure, mutate → read/relocate/restore, and **error → follow-up call** to verify exception safety and no leaked state), nested/re-entrant calls, and combining related public entry points.
   - **Rich values, recursive nesting & config modes:** use **nested mutable/draftable objects** (not just primitives) inside containers and frozen inputs; test **recursive nesting** (container inside container) and key repo configuration modes (default config alongside non-default toggles like `autoFreeze: false`, listeners, or optional plugins).
   - **Non-effects & cleanup:** caller inputs left unmutated, state rolled back and resources closed on error.
3. **Probe suspicious behavior up front.** When code looks broken or contradicts caller/domain expectations, confirm it with a small read-only runtime probe. Focus on real defects and genuine spec gaps—skip purely pedantic or unreachable type quirks that real callers cannot produce. Surface confirmed production bugs prominently in Step 1 so the user can decide whether to fix production code *before* writing tests around them.
4. **Reconcile with existing tests afterward.** If an existing test file exists, compare it against your drafted triage *after* step 3. Recover useful checks still in scope and note any unclear legacy tests.
5. **Format the approval packet for fast human decisions.** Present sections in reading order as **clean numbered lists** (**no tables**, no separate line-range `Behavior map`, and never bury behaviors or deferrals in prose). Use continuous numbering across all three buckets (`1..N`) so the user can reference items easily by number (e.g., `1–12 good`, `13B`, `14A`):
   - **Overview (1–2 sentences):** what this file's job is in plain English so the checklist has immediate context.
   - **Definitely wanted:** numbered list—**one concrete, plain-English behavior per item** (clear contracts, boundaries, parametrized validation/security rules, decorator/mixin contracts, state transitions, cleanup) with a short **why it matters**. Never squash a whole module into 3–4 vague umbrella summaries, and keep each item concise (1–2 crisp lines, not a dense paragraph).
   - **Probably wanted:** continuing the numbering as a numbered list—one concrete behavior per item (sensible edge cases, chained interactions, config/nesting combos) with its short **nuance / recommendation**.
   - **Needs your call:** continuing the numbering, covering **confirmed bugs spotted** (marked `Bug spotted:` with `file:line`, so the user can choose fix-now vs. log in `known-issues.md`) and any ambiguous behaviors or tradeoffs—**one decision per item**, written so the user can decide *without opening the source file*:
     - **Short title** *(with `file:line` for bugs or optional pointer)*
     - *Concrete example & what happens today:* 1–2 plain-English sentences giving a concrete trigger/example and the exact observable outcome (status code, error type, or return value—no unexplained jargon).
     - Clean **A / B / C** options, each stating its concrete consequence (e.g., locking in current behavior vs. leaving behavior open vs. fixing/logging a bug), with `*(recommended)*` on your suggested default.
   - **Owned elsewhere *(1 line)*:** note what neighboring modules own instead so responsibility boundaries are clear. Optionally add a 1-line **Auto-skipped** footnote for obvious dead/unreachable defensive fallbacks so they do not clutter `Needs your call`.

   Example approval packet shape:

   ```markdown
   **Overview:** Handles `/lint` and `/diff` requests by forwarding uploaded specs to the analyzer and mapping outcomes to API responses.

   ### Definitely wanted
   1. **Valid uploads reach the analyzer unchanged** — preserves caller inputs and exact `baseSpec`/`newSpec` order for `/diff`.
   2. **Parse failures map to `422` with field context** — gives callers a stable error category naming which uploaded field failed.

   ### Probably wanted
   3. **Analyzer timeouts return `422 SPEC_PARSE_ERROR` with no partial report** — matches current docs; nuance is whether timeouts should be `504`.

   ### Needs your call
   4. **Bug spotted: request deadline expires mid-analysis (`handlers.go:88`)**
      - *Example:* Client sets a 2s deadline and analysis exceeds it (`DeadlineExceeded`); today it falls through as a generic `500`.
      - **A.** Fix the handler to return a timeout response and add a regression test.
      - **B. *(recommended)*** Log in `known-issues.md` and keep this a test-only pass.
      - **C.** Defer tracking for later.
   5. **Already-cancelled request before analysis starts**
      - *Example:* Client disconnects during upload; today the handler still starts analysis before checking cancellation.
      - **A.** Lock in current behavior (always invoke the analyzer with the cancelled context).
      - **B.** Change handler to skip analysis when already cancelled *(edits production code)*.
      - **C. *(recommended)*** Leave unspecified for now and keep this a test-only pass.

   *Owned elsewhere:* upload size caps (`multipart.go`), auth (`auth_middleware.go`), and 500 formatting (`error_handler.go`).
   ```

**Done when:** every function, branch, and applied decorator/mixin is accounted for internally, callers/parametrized edge spreads/state-transition pairs/nesting/configs/guards are checked, concrete behaviors are laid out in `Definitely wanted` → `Probably wanted` → `Needs your call` order with continuous numbering, confirmed bugs and open tradeoffs include concrete examples and A/B/C options, and any existing test file has been reconciled afterward.

## Step 2. Write tests at the owning layer

Place every check at its **owning layer**—the lowest layer that actually owns the contract—so each behavior is proved once and refactors keep tests green:

- **Focused vs. integration split:** call modules, helpers, or handlers directly in focused tests for component invariants (limits, early rejection, resource closure, state transitions); exercise assembled wiring (real router, middleware chain, full request/response lifecycle, or local server) in integration tests for routing, access control, end-to-end contracts, telemetry wiring, and cross-boundary cleanup. When testing mainly through synthetic fakes or hand-built inputs, include a few end-to-end tests through the real client/wiring so harness assumptions can't drift.
- **Public seams & internal utility files:** test through public entry points first. When targeting an **internal utility/helper module**, verify its contracts **through public callers first** and import internal helpers directly *only* for complex pure logic unreachable through the public API. Never assert internal cache/state structures, and skip trivial 1-line type-guard wrappers or platform-native behavior checks.
- **Boundary split & cross-file handoffs:** assert a lower component's detailed rules exhaustively in its own focused tests; in higher callers, assert only how the caller handles the component's outcome or failure. Defer downstream-owned feature suites to the orchestrator's **cross-file handoff list** rather than pulling them into this file; reach through a sibling public API only when *this* file owns a subtle state rule that cannot otherwise be observed—without duplicating the downstream module's deep tests.
- **Boundary-only fakes & public dependency hooks:** keep real objects for pure logic and internal helpers; fake or stub only external boundaries (network, clock, I/O, external APIs). Apply the public-API rule to **fixtures, mocks, patches, and cleanup** too—use a dependency's supported hooks (e.g., mock HTTP transport, public config/store APIs) instead of monkeypatching its private methods or fields. Fall back to private access only if no public hook can exercise the behavior, and note the limitation in your handoff. Assert observable outcomes (required fields, error categories, side effects, cleanup) rather than internal call counts, call order, or incidental error wording.
- **Exact contracts, mutated reads & default config:** assert exact ordered collections/outputs when order and completeness are part of the contract (instead of loose containment matchers like `arrayContaining` / `toContainEqual`), and avoid pinning incidental order, casing, or another module's error wording (such as HTTP header/cookie attribute order or downstream library phrasing). Test read, query, or inspection operations on stateful objects *after a mutation* so returning stale/base state fails. Scope optional plugins or feature flags to the tests that need them so the default configuration stays exercised, and pass non-default values whenever verifying that a setting or argument is forwarded (so an ignored option fails).
- **Specific error assertions:** assert a concrete error class, error code, or meaningful message pattern on every throw/reject check so an unrelated runtime error (such as a `TypeError` on the next line) fails the test instead of passing a bare throw check.
- **Independent, explicit oracles:** assert explicit literals or worked examples—compute expected outputs independently from the code under test, and put explicit expected values in parameter tables instead of calculating them inside the test body.
- **DAMP, flat, readable, isolated tests:** group assertions by **one guarantee per test**—keep several assertions together when they prove a single outcome (e.g., status + header + zero downstream calls), and split checks that can change independently even when they share setup. Make every test and table row earn its keep—skip duplicate scenarios, far-off filler cases, direct tests of unused internal exports, and checks that only exercise language/stdlib behavior. Let helpers hide routine boilerplate, but keep every input that explains an assertion visible in the test, its parameter table, or a clear constant. Separate Arrange, Act, and Assert with blank lines. Keep test bodies linear with zero control flow (`if`/`for`/`try-except`), zero inline branching/ternary expressions in assertions, and zero wall-clock `sleep` waits—use parametrized tables (`pytest.mark.parametrize`, `it.each`, table-driven tests) only when cases share the same action and assertions (split accepted vs. rejected outcomes into separate tables). Restore any toggled global or default configuration in teardown (`afterEach` / fixture cleanup) so a mid-test failure cannot leak state.
- **Never edit production code without explicit user confirmation:** default every run to test-only—even when test files live colocated inside `src/`. Never modify production logic, exports, or seams for testability or bug fixes unless the user explicitly approved that specific change; log confirmed unfixed bugs in `known-issues.md` instead.

**Done when:** every approved behavior has a focused, readable test at its owning layer using public dependency hooks, independent explicit assertions (no branching/ternaries), visible assertion-driving inputs, blank-line-separated AAA phases, mutated-state reads, default and key non-default configs, no internal cache assertions, and untouched production code unless authorized.

## Step 3. Verify the batch and close mutation gaps

Coverage and mutations are **working guides** to expose missed branches and weak assertions—not the final quality score.

1. **Run focused verification (batched):** chain focused tests (normal + shuffled order, e.g., `pytest-randomly`, `--sequence.shuffle`, `--randomize`, or `-shuffle=on`, plus race/concurrency detection when supported), branch coverage, linter, and typechecker into one batched command where practical instead of running each check in a separate turn. Leave the full-repo suite run to the orchestrator's final wrap-up (or run it once at the end in single-file mode).
2. **Account for every uncovered line and branch:** measure branch coverage (and CRAP/complexity hotspots when overhauling a suite). Before mutating, either cover every remaining line/branch in the target file or explicitly justify why it is unreachable, deferred, or out of scope. Treat 100% coverage as a floor and re-walk your Step 1 checklist.
3. **Run the required automated mutation loop:** read [`mutation-triage.md`](mutation-triage.md), run the language's automated syntactic mutator scoped to this file (using a dedicated temp dir/worktree when running in parallel), filter noise, classify survivors, add tests for every **Real gap**, and **re-run the mutator** to confirm they die. Cap iterations at **2–3 passes**; if hard gaps still survive after pass 3, stop and report them for user advice rather than writing convoluted tests.
4. **Return concise handoff to orchestrator:** report test counts, coverage, grouped mutation summary, any cross-file handoffs to queue for other modules, and any confirmed bugs (leaving the working tree clean of temporary mutation artifacts).
5. **Post-review scoped re-verification (fresh Stage 3 fixer):** verify each forwarded semantic-mutation survivor and review finding against the code, apply **targeted edits** (avoid rewriting the whole test file from scratch) for valid issues (including deduplication and readability simplifications even when no bug would escape), and run one batched scoped re-verification (focused batch tests + shuffle + coverage + linter/typechecker, re-running the automated mutator only on changed/affected lines/areas; skip full semantic re-run unless tests were deleted or rewritten).
