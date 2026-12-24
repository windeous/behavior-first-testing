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

We tested both skills across 8 open-source repos in Python, TypeScript, and JavaScript — deleting all existing tests for full-file runs (29 core files) and replaying merged PRs from parent commits with only the production diff applied (8 PRs) — then audited every result read-only against upstream tests. Across all runs, PR updates averaged ~4–5 min, full-file runs averaged ~8 min/file, and every repo averaged **At to Above upstream**:

| Repo | Stack | Scope tested | Avg. coverage & mutations | Audit vs. upstream | Real bugs found |
|---|---|---|---|---|---|
| **encode/starlette** | Python (`pytest` + `mutmut`) | 12 core files + 1 PR | ~100% branch, ~93% `mutmut` | **Slightly above – Above** | 25 |
| **immerjs/immer** | TS (`Vitest` + `Stryker`) | 8 core files + 1 PR | ~100% line/branch, ~87% `Stryker` | **At – Above** | 8 |
| **pypa/packaging** | Python (`pytest` + `mutmut`) | 4 core files + 1 PR | 100% branch, ~96% `mutmut` | **At – Above** | 14 |
| **@testing-library/dom** | TS/JS (`Jest` + `Stryker`) | 4 core files + 1 PR | ~100% cov, 0 `src/` edits | **At – Above** | 20 |
| **pallets/flask** | Python (`pytest` + `mutmut`) | 1 core file + 1 PR | 100% branch, 93% `mutmut` | **Above** | 4 |
| **hynek/structlog** | Python (`pytest`) | 1 PR (4 files) | 100% changed branches | **Above** | 1 |
| **encode/httpx** | Python (`pytest`) | 1 PR | 100% changed branches | **Slightly above** | — |
| **npm/node-semver** | JS (`tap`) | 1 PR | 100% changed branches | **At** | — |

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
