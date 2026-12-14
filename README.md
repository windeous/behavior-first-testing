# behavior-first-testing

A Codex skill for writing unit tests that check real behavior instead of mirroring the code line by line. You approve what should be tested first, the agent writes the tests without touching production code, and then checks how strong they are using mutation testing and a fresh second-opinion review.

## Why this exists

AI-written tests often hit 100% coverage and still miss real bugs. They use loose assertions, only check the happy path, mock too many internals (so refactors break them), or quietly lock in bugs that are already in the code. This skill puts a quick human review step before any test gets written, then stress-tests the suite to find weak spots.

## How it works

The skill splits the work across small, focused steps (running files in parallel on multi-file runs) so context stays clean:

1. **Setup:** Checks the repo and makes sure a mutation testing tool (`Stryker`, `mutmut`, `gremlins`, `cargo-mutants`, or `PITest`) works. If it's missing, it asks permission to install it.
2. **Behavior review:** Reads the code and groups behaviors into 3 categories — **Definitely wanted**, **Probably wanted**, and **Needs your call** (unclear edge cases plus any bugs it spots right away, with concrete examples and A/B/C options). Nothing gets written until you approve and make your calls.
3. **Write & stress-test:** Writes focused tests for the approved behaviors, runs branch coverage, shuffled test order, linting, and type checks, then breaks the code with automated mutation testing (up to 2–3 fix passes) plus a separate agent that injects realistic bugs the automated tool can't generate.
4. **Fresh review:** A brand-new agent reads only the source code and the new tests — with no coverage or mutation numbers — to look for weak assertions, missing edge cases, and brittle tests.

**Test-only by default:** Production code is never edited without your explicit approval (even when tests live inside `src/`). Confirmed bugs are reproduced and listed in a single `known-issues.md` file.

## Key design choices

- **Readable review, not code dumps:** Internal line-by-line checks stay behind the scenes. You only see plain-English behaviors, concrete bug examples, and clear A/B/C choices.
- **Real fault testing, not just coverage:** Automated mutations catch missed branches and loose checks; a second agent introduces realistic mistakes (like skipping cleanup or leaking state between calls) that automated tools miss.
- **Hard cap on fix loops (2–3 passes):** If a mutation still survives after 3 tries, the agent stops and asks instead of writing hacked-together tests.
- **Test each thing once, in the right place:** Each file tests what it owns instead of duplicating checks across callers.

## Benchmark results

To check if this actually works, we took three well-tested open-source repos across TypeScript, JavaScript, and Python, deleted all of their tests, and ran `$behavior-first-testing` from scratch with no extra hints. Then we compared our generated tests against the original suites using mutation testing and an independent Claude Code review focused on real behaviors, edge cases, and bugs (not just coverage numbers):

| Repo & stack | Files tested | Test & mutation results | Review vs. upstream & real bugs found |
|---|---|---|---|
| **immer** *(TS, Vitest + Stryker)* | 8 core files (`immerClass`, `finalize`, `current`, `proxy`, `arrayMethods`, `patches`, `mapset`, `common`) | 99–100% coverage; `arrayMethods` + `patches` beat upstream on Stryker (**80.4%** vs. **79.0%**); 15/15 realistic faults caught on final batch | Later runs rated **at/above upstream**; found **6 real bugs matching open upstream GitHub issues/PRs** (`#1407`, `#1371`, `#1399`, `#1397`, `#1411`, `#1312`) |
| **pypa/packaging** *(Python, pytest + mutmut)* | 4 core files (`dependency_groups`, `direct_url`, `requirements`, `markers` — up to 1,471-line upstream suites) | 100% branch coverage; **94.6%–97.5% `mutmut`** killed; all in-scope realistic faults caught; ~10–12 min per run | **At or above upstream** on all 4 files (`dependency_groups` above; `markers` above on core logic); found **14 real bugs/spec gaps** (e.g. Linux kernel `platform_release` bug, legacy pickle normalization, `__slots__` unpickling) |
| **@testing-library/dom** *(TS/JS, Jest + Stryker)* | 4 core files in parallel (`role.ts`, `query-helpers.ts`, `label-text.ts`, `wait-for.js`) | 277 tests passing normal & shuffled (`0.7s`), typecheck clean, zero edits to production files in `src/` | **At upstream** (`role`, `label-text`) and **above upstream** (`query-helpers`, `wait-for`); found **19 real bugs/spec gaps** (e.g. ignored second role filter, hanging `waitFor` promises) |

Across all three repos, the fresh review caught real gaps even after 100% coverage and mutation testing — like assertions hidden inside callbacks that could silently never run, bare throw checks, missing edge cases, and live bugs.

## Files in this repo

- `SKILL.md` — Main workflow and rules.
- `references/file-worker.md` — How each file is reviewed, tested, and verified.
- `references/mutation-triage.md` — How mutation noise is filtered and survivors are fixed.
- `references/fresh-reviewer.md` — Checklist for the independent final review.
- `agents/openai.yaml` — Codex skill metadata.

## Install & use

Clone into your Codex skills folder:

```bash
git clone https://github.com/windeous/behavior-first-testing.git ~/.codex/skills/behavior-first-testing
```

Then run it in any repo:

```text
Use $behavior-first-testing to write tests for src/path/to/module.ts
```

For multiple files, list them (or name a folder) and the skill will run them in parallel.
