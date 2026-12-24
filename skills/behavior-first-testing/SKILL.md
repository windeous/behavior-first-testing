---
name: behavior-first-testing
description: Behavior-first testing workflow that triages file behaviors with human approval, writes layered tests, verifies with automated mutation testing, and runs a fresh metric-blind subagent review. Use when writing unit tests for existing files, overhauling a test suite, or auditing test strength.
---

# Behavior-First Testing

Work file by file through four stages: **recon & setup** → **triage & human decisions** → **layered tests & mutations** → **metric-blind fresh review**.

**Default rule — never edit production code without explicit user confirmation:** treat every run as test-only by default, even when test files live colocated inside `src/`. Only modify production code if the user explicitly approves a specific fix or seam change; otherwise log confirmed bugs in `known-issues.md` and write tests around approved behavior.

For a **single-file** request without subagents, verify/set up the automated mutation runner up front, read [`references/file-worker.md`](references/file-worker.md) directly for Steps 1–3, and dispatch a fresh Step 4 review subagent with [`references/fresh-reviewer.md`](references/fresh-reviewer.md).

## Orchestrator rules (multi-file / repo runs)

Keep the main agent a **lightweight orchestrator** so its context stays small across the whole repo and the user never has to start new sessions:

- **Hold only coordination state:** user conversation, the 1-page **repo contract map**, locked decisions, the **cross-file handoff list** (behaviors/mutants deferred to another file's batch), and repo-local **`known-issues.md`** (for confirmed unfixed bugs). Keep full source files, test files, and raw mutation logs out of the orchestrator's context.
- **Dispatch flat (depth-1) subagents** and point each role only to its own reference file so neither orchestrator nor workers pay for unrelated instructions.

## Stage 0. Recon and mutation-runner setup

Spawn a fresh, **lightweight recon subagent** to inspect repo layout, public entry points, caller edges, existing test conventions, and whether the language's automated mutation runner (`Stryker`, `mutmut`, `gremlins`, `cargo-mutants`, `PITest`) is installed and runnable. Keep recon fast—do not read full target source files that Stage 1 file workers will read anyway.

- Keep the 1-page **repo contract map** internal as orchestrator context passed to parallel file workers (`module/entry → owned contract & key callers`)—do not ask the user to review or approve it. If the repo already keeps a **test ownership map** (`tests/README.md` or `TESTING.md`), read and follow it so layer boundaries stay consistent. Keep caller-visible behaviors at public seams so internal modules stay refactorable, and target dense logic or boundary I/O with focused file tests.
- **Automated mutator is required up front:** if it is missing, explain why it is essential, show the exact non-intrusive install command (keeping unrelated lockfile/config noise out of git), and **ask the user for permission to install it**. Once approved, run the install (requesting escalated/network permission if sandboxed); only ask the user to run the command manually if the environment refuses escalation.

**Done when:** the 1-page repo contract map is ready and the automated mutation runner is confirmed working (or the missing-runner blocker is surfaced to the user).

## Stage 1. Parallel per-file triage and human approval gate

1. Spawn one fresh **file worker** per target file (in parallel for independent files). Instruct each worker to read [`references/file-worker.md`](references/file-worker.md) and pass only: the internal repo contract map, the target file path, and any queued **cross-file handoffs** for that file—no transcripts or logs from other files.
2. Each worker completes **Step 1** (performing its line-by-line sweep internally) and returns a human-ready triage packet in reading order: a 1–2 sentence **Overview**, continuously numbered **Definitely wanted** and **Probably wanted** concrete behaviors, **Needs your call** (open tradeoffs plus any confirmed bugs spotted), and a 1-line **Owned elsewhere** boundary note—with no separate line-range behavior map.
3. Present every file's Step 1 triage cleanly to the user in that exact order (`Definitely wanted` → `Probably wanted` → `Needs your call`)—preserving all concrete behavior items and plain-English **A / B / C** options verbatim (never collapsing behaviors into vague umbrella summaries or hiding deferrals in prose, and never dumping raw line-range maps). Ensure any **confirmed bugs spotted in Step 1** appear clearly in `Needs your call` so the user can choose to fix production code *before* writing tests around them.
4. Wait for the user's decisions (e.g., `1–12 good, 13B, 14B`) before writing any tests. If the user explicitly asked for an autonomous end-to-end pass, approve all Definitely/Probably wanted items, log confirmed bugs, and report deferred items at the end.

**Done when:** every target file has been swept internally, concrete behaviors are presented in `Definitely wanted` → `Probably wanted` → `Needs your call` order with continuous numbering and plain-English examples/options (including confirmed bugs up front), and approved vs. deferred items are locked.

## Stage 2. Resumed worker execution (Steps 2 & 3) + parallel semantic-patch prep

1. **Resume each file's worker** with its locked decisions to execute Steps 2 and 3 (using [`references/mutation-triage.md`](references/mutation-triage.md) for the required automated mutation loop, capped at 2–3 passes).
2. **In parallel with Step 2/3**, spawn a **separate adversarial semantic-mutation subagent** per file (instructed to read [`references/mutation-triage.md`](references/mutation-triage.md), passing **only the target source file**—blind to the tests being written). It drafts 8–15 realistic behavioral/refactoring bug patches against the production file in an isolated temp directory while the file worker writes tests and runs the syntactic mutator.
3. Record any items deferred to another module in the **cross-file handoff list** (to pass to that module's worker later), and record any confirmed unfixed bugs in a single repo-local `known-issues.md` (without creating extra ad-hoc markdown files).

**Done when:** each file worker reports passing suites/shuffle/lint/typecheck, covered or justified branches, clean automated mutation results (or clean escalation after pass 3), semantic patches are staged in temp storage, and the working tree is clean.

## Stage 3. Parallel semantic replay + fresh metric-blind review (Step 4) and wrap-up

1. As soon as a file worker finishes Stage 2, run **in parallel**:
   - **Replay the pre-generated semantic patches** in an isolated temp copy against the new tests (via the semantic-mutation subagent or a short replay script, dropping compile/apply failures, killed mutants, and equivalents) to collect surviving real gaps.
   - Spawn a brand-new, read-only **review subagent** per batch, instructed to read [`references/fresh-reviewer.md`](references/fresh-reviewer.md). Pass **only unbiased, metric-blind inputs**: target source file path(s), new/updated test file path(s), and caller references—omit coverage numbers, mutation scores, semantic-patch results, planning transcripts, and deferral rationales.
2. **Lean triage & single combined fix pass:** the orchestrator filters out *only* findings/survivors that directly contradict locked or deferred user decisions (without reading full source/test files itself), then resumes the file worker **once** with both surviving real semantic gaps and valid review findings (including deduplication and readability simplifications even when no bug would escape) to verify against the code, apply fixes, and run one batched **scoped re-verification** (focused batch tests + shuffle + lint/typecheck, re-running the mutator only on changed/affected areas; skip full semantic re-run unless tests were deleted or rewritten).
3. Close completed workers, clean up temp patch copies, run a final cross-batch full-suite + shuffle check, update `known-issues.md` if Step 4 uncovered new confirmed bugs, and report a concise final summary (including accepted vs. dismissed review findings and all confirmed bugs). On multi-file baselines, offer to save or update a concise ~25-line **test ownership map** (`tests/README.md` or `TESTING.md`) so future diff-based updates (`$behavior-first-test-update`) preserve the same layer boundaries.

**Done when:** every batch's semantic replay and metric-blind review have been triaged and re-verified, cross-batch suites pass, `known-issues.md` and the final report include all confirmed bugs, no unapproved edits to production code exist, and no temporary mutation artifacts remain.
