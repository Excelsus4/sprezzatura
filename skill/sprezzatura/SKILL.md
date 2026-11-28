---
name: sprezzatura
description: >-
  Read-only, diff-first QA audit for environment-dependent defects that pass local tests
  but break elsewhere: locale casing and formatting, clocks/DST/sleep, file paths and
  encodings, mid-write crashes, concurrency and retries, numeric edges, serialization
  drift, network failures, resource lifetime, trust boundaries, and first-run/migrations.
  Profiles reachability deterministically, runs isolated per-cluster reviewers, and
  filters every candidate through a fresh-context blind verifier. Use when the user
  invokes /sprezzatura or /spz, or explicitly asks for an environmental, edge-case,
  robustness, or pre-release boundary audit. Do NOT auto-trigger on routine coding,
  debugging, refactoring, unit-test writing, general PR/style review, load/performance
  testing, or incidental keyword mentions (can spawn up to 6 subagents).
---

# Sprezzatura (`/sprezzatura`, `/spz`) — Read-Only Fault-Cluster QA Audit

Sprezzatura audits a diff, path, or repository for defects that pass local tests but fail under real-world environments—different locales, DST jumps, non-ASCII paths, mid-write crashes, or concurrent retries. It activates only reachable fault clusters, assigns each an isolated read-only reviewer with a single compact card, and passes normalized evidence to a fresh-context blind verifier that re-reads the code and attempts to refute every claim.

> **Core Invariants (Non-Negotiable):**
> 1. **Strictly Read-Only by Default:** Never modify target repository source files during an audit.
> 2. **Never Auto-File Issues:** Present findings and drafts first; file GitHub issues or backlog items ONLY after explicit user confirmation of selected IDs and duplicate-fingerprint checks.
> 3. **0 Findings (`CLEAN`) Is a Valid, High-Scoring Outcome:** Never invent speculative bugs to justify a run.
> 4. **Never Confuse Silence With Completion:** Always disclose completed vs. skipped vs. timed-out charters.

---

## Invocation & Modes

```text
/sprezzatura [path-or-scope] [--mode quick|standard|deep] [--repo] [--prove]
/spz [path-or-scope] [--mode quick|standard|deep] [--repo] [--prove]
```

| Mode | Active Hunters | Verification Stage | When to Use |
|---|---:|---|---|
| `quick` | `0–1` | 1 Blind Verifier | Small diff or single targeted risk check |
| `standard` *(default)* | Adaptive `0–3` | 1 Blind Verifier | Everyday PR/commit audit (target ≤5 contexts) |
| `deep` | `0–5` | 1 Blind Verifier *(prefer cross-model if available)* + opt-in `--prove` | Milestone / pre-release audit *(show budget notice if >3 hunters or `--repo`)* |

---

## Step-by-Step Procedure

### Stage 1 — Hybrid Surface Profiler (Orchestrator)
Record `{USER_LANGUAGE}` (matching the user's request language).

1. **Run the deterministic stdlib fingerprinter (single command, zero external deps; use `python3` on macOS/Linux if `python` is unavailable):**
   ```bash
   python "<skill_dir>/scripts/fingerprint.py" --repo "<repo_root>" --scope <auto|diff|merge-base|path|repo> [--path "<subpath>"] [--include-tests]
   ```
   - **Test-file hygiene:** Test files (`tests/`, `test_*.py`, `*_test.*`, `*.spec.*`) are excluded from candidate cluster scoring by default (`tests_excluded: true`, with `test_file_count` reported) so test harnesses do not drown out production signals; pass `--include-tests` (or target a test path directly via `--path`) when auditing tests.
   - **Default Scope Cascade (`--scope auto`):**
     1. Explicit `<path>` if provided by user.
     2. Working tree diff (staged + unstaged + untracked source files).
     3. Clean feature branch → diff against merge-base (`main`/`master`).
     4. Clean default branch with no diff → stop and ask the user to pick a target path or confirm `--repo` (never silently spray 500 legacy files).
2. **Establish Reachability & Adaptively Select Clusters (`0` to mode max):**
   - Inspect the JSON output (`detected_stacks`, `target_files`, `candidate_clusters` with concrete API/import/boundary evidence, and `unmatched_clusters`).
   - Select **only genuinely reachable clusters** (a small diff may earn `0` or `1` hunter — do NOT pad to 3).
   - **Weigh where the code runs, not only what it calls:** a cluster earns a hunter only if its trigger can happen in the environment the code is deployed to. A server or service the team runs on its own fixed hosts or images has one known locale, timezone, OS and filesystem, so clusters whose trigger is a different machine (default-locale casing and formatting, the host's timezone/DST, OS path and filesystem-encoding rules) describe failures that cannot occur there, and a hunter on them spends the budget the real risks need. Skip them and name the reason in the `Skipped Clusters` note. Keep such a cluster when its trigger travels in the input rather than the host (a client-sent timezone, user-typed non-ASCII text, a peer's wire format) or the code itself crosses environments (converts between zones, shares files with another OS). For the clusters you keep, put the server's own variance into `{STACK_SUMMARY}` so the hunter reads its card in those terms: the same request arriving on two instances at once, a SIGTERM between commit and side effect during a rolling deploy, an upstream timing out, a caller crossing a trust boundary, a production schema lagging the code. Desktop apps, CLIs, libraries, and anything shipped to machines the team doesn't control keep the full environment set.
   - Cite concrete evidence from `fingerprint.py` for every selected cluster. You may nominate **at most 1 unlisted cluster** only if you cite a specific entry point and a plausible broken product contract.
   - Bind each selected cluster to its exact target file slice and entry points (plus 1-hop callers/callees needed to judge reachability).
3. **Print a Compact Pre-Flight Lock (≤4 lines):**
   - Scope & revision (`git rev-parse --short HEAD` or `working-tree`), detected stack(s), active clusters, and a 1-line `Skipped Clusters` note.
   - If `--repo` or `deep` with `>3` hunters was implicitly triggered, confirm cost/scope before fanning out.

---

### Stage 2 — Isolated Parallel Cluster Hunters (Read-Only)
Spawn **1 fresh, isolated read-only subagent per selected cluster** in parallel using the Stage 2 template in [prompt_templates.md](./references/prompt_templates.md):
- **Antigravity (`agy`):** `invoke_subagent` with `TypeName: "research"` (or `"self"` strictly instructed read-only), `Model: "inherit"`.
- **Claude Code:** `Agent` tool (fresh context, read-only tools only).
- **Codex CLI:** Isolated `codex exec -s read-only` workers; if the client lacks parallel isolation, run sequentially and **explicitly disclose reduced independence** in the final report.

**Hunter Rules:**
- **Zero Cross-Talk:** Hunters never see each other's findings or cards.
- **Load Only One Card:** Pass ONLY the assigned card (`references/clusters/<card>.md`), the detected stack profile, and the assigned file slice.
- **Stack Applicability Gate:** Hunters MUST honor the card's `Per-Stack Applicability` section (e.g., never flag locale-independent Python `str.lower()` or JS `toLowerCase()` under `locale-casing`).
- **Evidence Contract (Pre-Verifier Hard Filter):** Every candidate finding MUST populate ALL required fields (`cluster`, `probe_id`, `file:line`, `symbol`, `origin: regression|pre-existing`, `trigger_input`, `expected_contract`, `actual_failure`, `traced_path`, `user_impact`). Drop any candidate missing a field before Stage 3.
- **Hard Cap:** Maximum `4` findings per hunter, `0` floor. **Problem-only** (no unsolicited code patches or style nits).
- **UX Hygiene:** While hunters run in parallel, do not stream partial analysis; wait until all complete or time out, and record any unfinished/timed-out hunter explicitly.

---

### Stage 3 — Fresh-Context Blind Verifier
If all hunters returned `0` valid candidates, skip Stage 3 and jump straight to Stage 4 (distinguishing clean completion from any timed-out hunter).

Otherwise, spawn **1 fresh clean-context Verifier subagent** using the Stage 3 template in [prompt_templates.md](./references/prompt_templates.md):
- **Blind Input Rule:** Strip all hunter prose, persuasion, confidence scores, and severity labels. Pass ONLY the normalized structured evidence records + target repo read access.
- **Refutation-First Posture:** For every candidate, the Verifier MUST re-read the cited `file:line` and upstream callers/callees/contracts and **actively try to disprove it** (`DISPROVED` if guarded upstream, unreachable, wrong stack semantics, or governed by a different contract such as a wire spec requiring decimal dots).
- **Deduplicate & Rank:** Merge findings sharing one root cause and one fix. Assign `CONFIRMED: Blocker | Major | Watch` (max `10` findings per report).
- **Stable Fingerprints:** Compute a deterministic 10-char fingerprint per confirmed finding via:
  ```bash
  python "<skill_dir>/scripts/fingerprint.py" --hash "<cluster>" "<normalized_rel_path>" "<symbol>" "<probe_id>"
  ```
- **Prune Tally:** Return a single count line (`N raw -> M confirmed, K pruned`). Keep discarded hypotheses off the user's first screen.

---

### Stage 3.5 — Opt-In Executable Proof (`Verify` / `--prove`)
Run ONLY when the user explicitly passes `--prove` (on Verifier-confirmed `Blocker`/`Major` findings, capped at `N=5`) OR invokes `Verify <ID>` on a specific finding after Stage 4:
1. **Heavy-Build Guard:** If the target requires Unity Editor, native GUI, or external hardware, do NOT fake a partial harness — keep `STATIC-ONLY` and state why.
2. **Isolated Scratch Execution:** Run in a disposable temp directory or detached `git worktree` outside the target tree, with no network access and zero edits to lockfiles or target files. Clean up scratch space immediately after.
3. **Real Entry-Point + Control Requirement:** A probe earns `PROVEN` ONLY if it fails through the **actual product entry point** at the audited revision AND a matching **control input passes** on the same entry point. Record OS/runtime/locale environment.
4. **Status Tags:** `PROVEN` | `STATIC-ONLY` | `REPRO-FAILED` *(unproven, not automatically false)*.

---

### Stage 4 — First-Screen Report & Opt-In Action Loop
Deliver the report in `{USER_LANGUAGE}` following strict anti-slop ergonomics:

1. **First Screen (Top 3 Lines — Answer 3 Questions):**
   - **What breaks for the user?** (Count + headline impact, or explicit `0 findings` across `X/Y completed charters` + any timed-out charter warning).
   - **What evidence supports it?** (`STATIC-ONLY` vs `PROVEN`, revision, prune tally `N raw -> M confirmed`).
   - **What to do next?** (Smallest concrete next step).
2. **Confirmed Findings Table & Concise Cards (Problem-Only):**
   - For each confirmed finding (`F01..F10`): ID, Fingerprint (`sprezzatura:<fp>`), Severity, Proof Tag, Origin (`regression` vs `pre-existing`), `file:line`, Trigger, Broken Contract, User Impact, and Smallest Next Check.
   - Keep raw hunter logs and rejected hypotheses out of the main output (only print if user asks).
3. **Optional Local Export & Recheck Diff:**
   - If a prior `.sprezzatura/last_run.json` exists for the same scope (only written when user opts in or invokes export/file), compare fingerprints and tag each item `NEW` | `STILL-PRESENT` | `RESOLVED` | `FLAPPING`.
4. **Action Footer (Never Auto-Execute):**
   Offer three crisp follow-ups:
   - **`Verify F01`** — Run isolated scratch reproduction through the product entry point (`PROVEN` / `REPRO-FAILED`).
   - **`File F01, F02`** — Preview exact issue text + destination (`gh issue create` or `BACKLOG.md`), run `gh issue list --search "sprezzatura:<fp>"` duplicate check, and create **only after explicit confirmation**.
   - **`Recheck`** — Re-run the same cluster & trigger/control after a fix to confirm `RESOLVED`.

---

## Validation Checklist (Before Delivering Report)
- [ ] `fingerprint.py` ran cleanly and scope/skipped clusters were disclosed in ≤4 lines.
- [ ] Every active hunter ran in an isolated read-only context with ONLY its assigned card and target slice (or sequential fallback was explicitly disclosed).
- [ ] Every hunter respected the card's `Per-Stack Applicability` matrix and problem-only rule.
- [ ] Stage 3 Verifier ran blind (without hunter confidence/narrative) and actually re-read cited code + callers.
- [ ] Completed vs. unfinished/timed-out charters are explicitly separated on the first screen.
- [ ] Zero target files were modified and zero external issues were filed without explicit user confirmation.
