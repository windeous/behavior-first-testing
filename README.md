# behavior-first-testing

A Codex skill for writing unit tests that protect real behavior instead of echoing implementation lines. It separates behavior approval from test authoring, enforces a test-only default, and verifies test strength with automated mutation testing, adversarial semantic faults, and an unbiased fresh review.

## Why this exists

AI-generated tests routinely hit 100% line coverage while missing the bugs that matter: weak assertions, happy-path-only checks, mocked internals that break on refactors, and tests that silently lock in production defects. `behavior-first-testing` puts a fast human decision gate in front of test writing and uses mechanical fault injection plus a metric-blind review to catch gaps before you trust the suite.

## How the workflow runs

The skill uses a **role-split orchestrator** (`SKILL.md` coordinates; focused workers load only their own reference files in `references/`) so multi-file runs keep context lean across a repository:

1. **Stage 0 — Recon & mutator setup:** Builds an internal repo contract map (so parallel workers respect module boundaries) and verifies—or asks permission to install—the language's automated mutation runner (`Stryker`, `mutmut`, `gremlins`, `cargo-mutants`, or `PITest`).
2. **Stage 1 — Human triage gate:** Inspects source, callers, and applied decorators/mixins, then presents continuously numbered behaviors in plain English: **Definitely wanted** → **Probably wanted** → **Needs your call** (including confirmed bugs spotted up front with concrete examples and A/B/C options). You approve in one line (e.g. `1–27 approved, 28B`).
3. **Stage 2 — Layered tests & mutation loop:** Writes flat, DAMP tests at the owning layer (parametrized valid/boundary/near-miss spreads, state-transition pairs, specific error matchers), verifies branch coverage, shuffled execution, linting, and typechecking, runs a capped (2–3 pass) syntactic mutation loop, and follows up with a separate adversarial semantic-mutation subagent.
4. **Stage 3 — Fresh metric-blind review:** Spawns a brand-new reviewer that sees only source, tests, and callers—no coverage percentages or mutation scores—to catch weak assertions, missing interactions, and refactoring coupling.

**Default guardrails:** Never edits production code without explicit confirmation (even when tests are colocated inside `src/`). Confirmed unfixed defects are reproduced and logged in a single repo-local `known-issues.md`.

## Key design choices

- **Fast human review, zero map bloat:** Line-range sweeps and the repo contract map stay internal to the agents. You only review plain-English behaviors, concrete bug repros, and numbered A/B/C tradeoffs.
- **Mechanical fault verification over coverage alone:** Automated syntactic mutators kill blind spots, and a separate adversarial subagent injects realistic refactoring bugs (dropped cleanup, mutated caller inputs, stale caches, broken second-call state) that syntactic mutators cannot express.
- **Capped mutation loops (2–3 passes):** Stubborn survivors after pass 3 are escalated with context instead of letting the agent hack brittle or convoluted assertions.
- **Owning-layer isolation:** Each behavior is proved once at the lowest layer that owns it; downstream behaviors are queued onto a cross-file handoff list rather than duplicated across callers.

## Verification & benchmark results

To verify that the workflow produces suites comparable to reputable open-source projects, we stripped all tests from three well-tested repos across TypeScript, JavaScript, and Python, ran `$behavior-first-testing` from scratch with zero coaching, and evaluated the output against the original upstream suites using both automated mutators and independent read-only behavior audits (Claude Code judging real behaviors, edge cases, defects, and test craft):

| Repo & stack | Modules tested | Execution & mutation signal | Audit vs. upstream & real bugs found |
|---|---|---|---|
| **immer** *(TS, Vitest + Stryker)* | 8 core modules (`immerClass`, `finalize`, `current`, `proxy`, `arrayMethods`, `patches`, `mapset`, `common`) | 99–100% coverage; `arrayMethods` + `patches` beat upstream on Stryker (**80.4%** vs. **79.0%**); 15/15 semantic faults killed on final batch | Later runs rated **at/above upstream**; surfaced **6 real defects matching live upstream GitHub issues/PRs** (`#1407`, `#1371`, `#1399`, `#1397`, `#1411`, `#1312`) |
| **pypa/packaging** *(Python, pytest + mutmut)* | 4 core modules (`dependency_groups`, `direct_url`, `requirements`, `markers` — up to 1,471-line upstream suites) | 100% branch coverage; **94.6%–97.5% `mutmut`** killed; **100%** in-scope semantic faults killed; ~10–12 min/run | **At or above upstream** on all 4 modules (`dependency_groups` above; `markers` above on core logic); surfaced **14 confirmed real defects/spec gaps** (e.g. Linux kernel `platform_release` bug, legacy pickle normalization, `__slots__` subclass unpickling) |
| **@testing-library/dom** *(TS/JS, Jest + Stryker)* | 4 core modules in parallel (`role.ts`, `query-helpers.ts`, `label-text.ts`, `wait-for.js`) | 277 tests passing normal & shuffled (`0.7s`), typecheck clean, zero edits to production files in `src/` | **At upstream** (`role`, `label-text`) and **above upstream** (`query-helpers`, `wait-for`); surfaced **19 confirmed real defects/spec gaps** (e.g. ignored secondary role filters, hanging `waitFor` promises) |

Across all three repos, the metric-blind Step 4 review consistently caught issues missed even after 100% coverage and syntactic mutation—including hidden assertions inside callbacks, weak error matchers, missing negative controls, and live production bugs.

## Repository layout

- `SKILL.md` — Orchestrator workflow and default rules.
- `references/file-worker.md` — Per-file triage, test-writing, and verification playbook (Steps 1–3).
- `references/mutation-triage.md` — Syntactic mutation noise filtering, survivor triage, and adversarial semantic mutation pass.
- `references/fresh-reviewer.md` — Metric-blind Step 4 review rubric.
- `agents/openai.yaml` — Codex skill UI metadata.

## Installation & usage

Clone directly into your Codex skills directory:

```bash
git clone https://github.com/windeous/behavior-first-testing.git ~/.codex/skills/behavior-first-testing
```

Then invoke it inside any repository:

```text
Use $behavior-first-testing to write tests for src/path/to/module.ts
```

For multi-file runs, list the target files (or ask for a module/directory) and let the orchestrator run workers in parallel.
