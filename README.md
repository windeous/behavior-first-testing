# behavior-first-testing

Two agent skills (tested on Codex and Claude Code) for writing and maintaining unit tests that check real behavior instead of mirroring code line by line:

- **`behavior-first-testing`** — Write tests for existing files or overhaul a test suite. You approve what should be tested first, the agent writes tests without touching production code, then stress-tests them with mutation testing and a fresh second-opinion review.
- **`behavior-first-test-update`** — Lightweight day-2 workflow for updating tests on a PR or `git diff`. Stays scoped to the change, proves bugfixes fail when reverted, runs diff-scoped mutations when supported, and finishes with a fresh read-only diff review (~2–6 min).

## Why this exists

AI-written tests often hit 100% coverage and still miss real bugs. They use loose assertions, only check the happy path, mock too many internals (so refactors break them), silently weaken existing tests on PRs, or lock in bugs already in the code. These skills put clear behavior checks before code edits, then test the suite against real faults and an independent review.

## How they work

### `behavior-first-testing` (whole files / overhauls)

1. **Setup:** Checks the repo and makes sure a mutation testing tool (`Stryker`, `mutmut`, `gremlins`, `cargo-mutants`, or `PITest`) works. If it's missing, it asks permission to install it.
2. **Behavior review:** Reads the code and groups behaviors into 3 categories — **Definitely wanted**, **Probably wanted**, and **Needs your call** (unclear edge cases plus any bugs it spots right away, with concrete examples and A/B/C options). Nothing gets written until you approve and make your calls.
3. **Write & stress-test:** Writes focused tests for approved behaviors, runs branch coverage, shuffled test order, linting, and type checks, and runs automated mutation testing (capped at 2–3 fix passes). In parallel, a separate agent drafts realistic production bug patches from the source code alone (blind to the tests) so they are ready to replay as soon as the tests finish.
4. **Replay & fresh review:** Replays those realistic bug patches in a temp copy while a brand-new read-only agent reviews only the source code and new tests (with no coverage or mutation numbers) to catch weak assertions, missing edge cases, and bloated or hard-to-read tests. Surviving real gaps and review fixes land in one combined cleanup pass.

### `behavior-first-test-update` (PRs & `git diff`)

1. **Diff check:** Reads the diff and nearby tests. Only pauses with A/B/C choices if the change is ambiguous, breaks an existing test contract, or introduces a suspected bug.
2. **Targeted update & verify:** Adds or updates focused tests in the matching existing sections without weakening existing assertions, verifies bugfix tests actually fail when the fix is reverted in a temp copy, runs affected tests/coverage/lint/types, and runs diff-scoped mutations (`Stryker --since`, `cargo-mutants --in-diff`, `gremlins --diff`, or `mutmut`/`PITest` on large diffs).
3. **Fresh diff review:** A brand-new read-only reviewer inspects only the production diff, test diff, and nearby code to catch weakened assertions, missed interactions, misplaced sections, and filler rows.

**Test-only by default:** Production code is never edited without your explicit approval (even when tests live inside `src/`). Baseline runs log confirmed unfixed bugs in `known-issues.md`; PR updates report newly introduced PR bugs directly in chat for the PR author.

## Benchmark results

### Full-file baseline (`behavior-first-testing`)

We took five well-tested open-source repos across TypeScript, JavaScript, and Python, deleted their tests, ran `behavior-first-testing` from scratch, and compared the results against upstream using mutation testing and independent Claude Code reviews:

| Repo & stack | Files tested | Test & mutation results | Review vs. upstream & real bugs found |
|---|---|---|---|
| **immer** *(TS, Vitest + Stryker)* | 8 core files (`immerClass`, `finalize`, `current`, `proxy`, `arrayMethods`, `patches`, `mapset`, `common`) | 99–100% coverage; `arrayMethods` + `patches` beat upstream on Stryker (**80.4%** vs. **79.0%**); 15/15 realistic faults caught | Later runs rated **at/above upstream**; found **6 real bugs matching open upstream GitHub issues/PRs** (`#1407`, `#1371`, `#1399`, `#1397`, `#1411`, `#1312`) |
| **pypa/packaging** *(Python, pytest + mutmut)* | 4 core files (`dependency_groups`, `direct_url`, `requirements`, `markers` — up to 1,471-line upstream suites) | 100% branch coverage; **94.6%–97.5% `mutmut`** killed; ~10–12 min per run | **At or above upstream** on all 4 files; found **14 real bugs/spec gaps** (9 matched upstream issues/PRs/`XXX` comments) |
| **@testing-library/dom** *(TS/JS, Jest + Stryker)* | 4 core files in parallel (`role.ts`, `query-helpers.ts`, `label-text.ts`, `wait-for.js`) | 277 tests passing normal & shuffled (`0.7s`), typecheck clean, zero edits to `src/` | **At to above upstream**; found **19 real bugs/spec gaps** (7 matched upstream issues/PRs/`TODO`s) |
| **pallets/flask** *(Python, pytest + mutmut)* | `src/flask/sessions.py` (HTTP cookies/signing) | 87 tests, 100% branch coverage, 136/146 `mutmut`, 15/15 realistic faults | **Above upstream**; found **3 real issues** (`NullSession.__ior__`, `APPLICATION_ROOT=None` cookie `Path`, Werkzeug `Vary` header drop) |
| **encode/starlette** *(Python, pytest + mutmut — Sonnet 5.6 & Codex 6.2 Sol)* | 12 core ASGI files across 4 batches (`cors`, `staticfiles`, `requests`, `gzip`, `sessions`, `websockets`, `formparsers`, `base`, `authentication`, `body_limit`, `endpoints`, `opentelemetry`) | 1,736 tests, **99–100% branch coverage** (11/12 at 100%), `mutmut` 85%–100% killed, `ruff` & strict `mypy` clean | **5 Above**, **6 Slightly above**, **1 At**, **0 Below** by Opus 5.6; **25 real issues confirmed** (e.g., `is_disconnected()` body drop/hang, GZip dropping `push`/`debug`, `BaseHTTPMiddleware` silent `form()` loss & truncated streams, parameterized mounts putting concrete paths in `http.route`) |

### Day-2 PR updates (`behavior-first-test-update`)

We replayed real merged PRs across 8 open-source repos (checking out the parent commit and applying only the production diff, with zero git history) using both Codex and Claude Code, then audited each diff read-only against the original PR tests:

| Repo & PR | Stack | Model | Time | Audit vs. upstream PR tests |
|---|---|---|---|---|
| **flask** `#6096` (IPv6 `SERVER_NAME` fix) | Python / pytest | Codex 6.2 Sol | 7m 11s | **Above** (caught `localhost:65536` regression in the PR) |
| **packaging** `#1250` (env caching perf) | Python / pytest | Codex 6.2 Sol | 6m 55s | **Slightly above** (actually tested caching; upstream didn't) |
| **starlette** `#3435` (HTTP 103 Early Hints, 4 files) | Python / pytest | Codex 6.2 Sol | 6m 05s | **Above** (100% coverage across all 71 files incl. `tests/`) |
| **immer** `#1375` (replacement Set finalization) | TS / Vitest + Stryker | Codex 6.2 Sol | 7m 17s | **Slightly above** (15/16 Stryker; caught 2 live Set regressions in the PR) |
| **structlog** `#805` (async callsite thread name, 4 files) | Python / pytest | Codex 6.2 Sol | 5m 33s | **Above** (5/5 capture + 5/5 reset paths vs. upstream's 3/5 + 0/5; caught nested sync-log leak) |
| **httpx** `#3187` (queryparam quoting) | Python / pytest | Sonnet 5.6 | 3m 55s | **Slightly above** (15/17 cases fail on pre-PR code across 5 URL components) |
| **@testing-library/dom** `#1319` (anonymous custom elements) | TS / Jest | Sonnet 5.6 | 2m 53s | **Slightly above** (caught real `null`/`undefined` crash introduced by the PR) |
| **node-semver** `#878` (tilde `includePrerelease` lower bound) | JS / tap | Sonnet 5.6 | 1m 58s | **At** (exact branch parity with upstream in 12 tight fixture rows) |

## Files in this repo

- `skills/behavior-first-testing/` — Whole-file / suite overhaul skill (`SKILL.md`, `references/`, `agents/openai.yaml`).
- `skills/behavior-first-test-update/` — PR / `git diff` update skill (`SKILL.md`, `references/`, `agents/openai.yaml`).

## Install & use

Install both skills with the Skills CLI:

```bash
npx skills add windeous/behavior-first-testing
```

Or clone once and symlink into your Codex or Claude Code skills folder:

```bash
git clone https://github.com/windeous/behavior-first-testing.git ~/.agents/repos/behavior-first-testing

# Codex
ln -s ~/.agents/repos/behavior-first-testing/skills/behavior-first-testing ~/.codex/skills/behavior-first-testing
ln -s ~/.agents/repos/behavior-first-testing/skills/behavior-first-test-update ~/.codex/skills/behavior-first-test-update

# Claude Code
ln -s ~/.agents/repos/behavior-first-testing/skills/behavior-first-testing ~/.claude/skills/behavior-first-testing
ln -s ~/.agents/repos/behavior-first-testing/skills/behavior-first-test-update ~/.claude/skills/behavior-first-test-update
```

Then run either skill in any repo:

```text
Use $behavior-first-testing to write tests for src/path/to/module.ts
Use $behavior-first-test-update to update tests for my current git diff
```
