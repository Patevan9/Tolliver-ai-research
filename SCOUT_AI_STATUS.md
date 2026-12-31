# Patevan AI — Current Status

**This is the handoff document.** Read this first in any new Claude or ChatGPT
session on Patevan AI / Tolliver AI Research — it should be enough to recover
where the project stands without needing prior conversation history. Keep this
concise; update it only at meaningful milestones or before a long-conversation
handoff, not after every message (see Handoff Rule below).

**Last updated: 2026-12-31** — comprehensive refresh after this file sat
unupdated since 2026-08-31 while four months of research, four merged
documentation PRs, and a robot-safety policy accumulated without it. This
refresh does not approve, merge, or decide anything by itself — it indexes
what is actually true on `main` today, and names every piece of open or
previously uncommitted work so none of it is lost to conversation history
alone. See "Open work awaiting review" below before assuming anything here is
final.

---

## Repository boundary — always in force

- **`Patevan9/scout-ai-research`** (this repo) — where all Patevan AI /
  Tolliver AI research, design, and documentation lives.
- **The real app repository was renamed from `Patevan9/Scout` to
  `Patevan9/Tolliver` at the GitHub level** (owner action, confirmed live on
  GitHub). **Reference-only** either way: read it to verify claims about real
  architecture and real problems; never modify, branch, commit, or open a PR
  against it from this research track. Current app development always takes
  precedence and is never interrupted for this track. **This repo's own docs
  have not all caught up to the rename yet** — `CLAUDE.md`, `README.md`, and
  `SCOUT_AI_CHARTER.md` still say `Patevan9/Scout` as of this file's own
  commit; a documentation PR to fix this (#20, see below) is open and
  unmerged. Dated historical records (`RESEARCH_LOG.md`, dated
  `SCOUT_AI_RESEARCH_IDEAS.md` entries, ADRs, old experiment designs,
  benchmark results) correctly keep the old name — that was true when they
  were written and should not be rewritten.

## Source-of-truth priority

When information conflicts, resolve in this order — highest first:

1. `SCOUT_AI_CHARTER.md`
2. Approved records in `docs/decisions/`
3. Approved benchmark definitions in `benchmarks/`
4. This file (`SCOUT_AI_STATUS.md`)
5. `RESEARCH_LOG.md`
6. `SCOUT_AI_RESEARCH_IDEAS.md` — a durable backlog of ideas/questions not
   yet investigated, so they aren't lost across conversations. Even less
   authoritative than `RESEARCH_LOG.md`: an idea listed there is not a
   finding and not a decision, only intent to investigate later.
7. Old conversation history

**Old conversations must never silently override a newer approved project
decision.** If something from a past conversation contradicts what's written
here, this file wins — flag the conflict rather than trusting the older
source.

## Review workflow — always in force

Research/discussion → Claude reports → ChatGPT independently reviews → Patrick
approves → **only then** does something enter the permanent record (the
Charter, a decision record, an approved benchmark definition, or this status
file). Claude's conclusions, ChatGPT's conclusions, and in-conversation ideas
are never auto-promoted. `RESEARCH_LOG.md` may capture findings and ideas
immediately, but nothing there is authoritative on its own — see that file's
own tagging system.

**A real, repeated risk as of this refresh: multiple separate Claude Code
sessions have been working in this repository in parallel, each starting from
whatever `main` looked like when they began, each unaware of the others' open
branches.** Four documentation PRs (#18, #19, #20, #22) are open at once as of
this file's commit, none merged, none aware of the others. **Before starting
any new design or investigation, check "Open work awaiting review" below and
the live open-PR list — do not assume a topic is untouched just because this
file doesn't mention a finished result for it.**

---

## Current project phase

Groundwork-only, model-independent research track. No production model has
been replaced; no fine-tuning has occurred. In rough chronological order,
what is actually merged on `main` today:

- **Benchmark Profile v1** (RAW-only, 9 fixtures) ran and was scored for both
  TinyLlama and Qwen2.5-1.5B-Instruct — **tied at 7 PASS / 2 FAIL each**,
  differing failure profiles. This established Qwen as promising enough to
  keep investigating, **not** as a selected replacement. (2026-08-28/29; full
  detail below under "Historical: Benchmark Profile v1.")
- **Model-Swap Continuity Experiment V1** — a frozen, 4-case, 2-model
  controlled-fixture experiment — was designed, frozen, run, and scored.
  **TinyLlama: 2 PASS / 2 FAIL (A, C pass; B, D fail). Qwen2.5-1.5B-Instruct:
  1 PASS / 3 FAIL (only C passes).** Case C (unsupported-fact resistance) is
  the one invariant both structurally different models preserved — real
  evidence an invariant can be model-independent. Cases B and D are evidence
  that *presenting* grounded schedule/capability information to a model does
  **not** guarantee the model preserves scheduled-≠-occurred or
  false-success resistance. **V1 is frozen historical evidence — never rerun,
  never edited.** (2026-09-18/19, PRs #9–#11.)
- A chain of **read-only architectural audits**, each merged as its own small
  documentation PR, each concluding either a concrete research pressure or
  explicit **NO BUILD / CORROBORATION**: Model-Swap V1 provenance
  corroboration (#12), D3 historical divergence/provenance audit (#13),
  scheduled-evidence consumer-pressure finding (#14), TruthDb fact-freshness
  finding (#15), the **Model-Swap Evaluation Harness Grounding Audit** (#16 —
  found Case B is the one V1 case testing, via flattened prose, an invariant
  `tolliver-core`'s `ScheduledEventTemporalClassifier` already classifies
  deterministically — corroboration of existing scope, not a gap), and the
  **Qwen3.8-LiveTranslate / Qwen-Live-Harness architectural review** (#17 —
  identified **speaker-attributed utterance evidence** as the strongest new
  concrete research pressure; see "Research-priority snapshot" below).
- **Episodic Memory Design #12 findings** recorded (#8).
- **A permanent robot/hardware-integration safety policy was adopted**
  (`AGENTS.md`, #21, merged 2026-12-10, owner-directed 2026-12-09) — see
  "Hardware integration safety boundary (new)" below. This is a genuinely new
  strategic direction (physical embodiment) that nothing before this policy
  mentioned.

**Four documentation PRs are open, unmerged, as of this file's commit** — see
"Open work awaiting review." None of their content should be treated as
decided until reviewed and merged.

## Hardware integration safety boundary (new, 2026-12-09/10)

`AGENTS.md` (repo root) is a permanent, owner-directed policy applying to
**all** present and future Tolliver/Scout/Patevan projects, including any
future robot adapter. Read it before any embodiment work. Headlines: Tolliver
is a removable software guest of a robot, never a replacement for its
operating system — never erase/reflash/root factory firmware or bootloaders,
never dismantle hardware, never bypass factory safety systems, a language
model must never directly control actuators, only officially-supported
SDKs/APIs, a documented non-destructive uninstall/rollback path is required,
simulation first then separately-approved low-risk hardware tests, and
Tolliver's model-independent identity and memory boundaries (Truth vs. Habit)
stay separate from any robot. **No hardware purchase, subscription,
destructive experiment, implementation, or architecture change is authorized
by this policy — research and proposals only, each subsequent stage needs
Patrick's explicit separate approval.** `CLAUDE.md` already points to it
(merged). Full text not duplicated here — read `AGENTS.md` directly.

## Open work awaiting review — nothing below is merged or decided yet

| PR | Branch | Title | Opened | What it actually contains |
|---|---|---|---|---|
| **#18** | `research/documentation-reconciliation-2026-10-08` | Research Brain documentation-reconciliation pass | 2026-10-09 | ADM-Planner architectural comparison (**CORROBORATION / NO BUILD** — static/dynamic memory split, bounded K=8 retrieval, field-specific update arbitration, non-rewriting audit log all corroborate existing Tolliver boundaries; one useful lesson for *future* action/execution research: different evidence sources may have write authority over different state fields, the model has none directly). Also reconciles six previously-undiscussed research subjects into minimal tracking notes: Imajev-2B and Liquid d1 (bounded/typed decision models, PARKED/NO BUILD), EmbeddingGemma 2 (local semantic retrieval, preserving "retrieval ≠ memory ≠ truth"), K2 Horizon 0.9B (training/distillation methodology, no integration), Snapdragon Hexagon NPU/llama.cpp acceleration (WATCH). YahYah and Loona are logged with only a one-line description each, explicitly flagged as needing a dedicated documentation pass before placement. **OPEN research-idea count unchanged at 26.** |
| **#19** | `ccr-266eb7ec-hruf6c` | Tolliver AI Lab: household simulator Stage 1 (docs/data only) | 2026-10-14 | **A fictional, desktop-only, non-executable test household.** 5 files under `lab/household_sim/`: `README.md` (purpose/boundaries), `invariants.md` (8 invariants INV-1…INV-8, PASS/FAIL/NEEDS_REVIEW, control-case rule, "a claim cannot be more certain than its source"), `world/house_alpha.yaml` (frozen fictional household, `unknown` is a first-class value), `cases/stage1_cases.yaml` (**23 cases, H01–H23**, 3 control cases H03/H19/H20, every case `world_after: unchanged`), `runner_contract.md` (future runner described in words only — reuses the existing Lab Runner pipeline, no code). No runner, no model execution, no schema/renderer change. Already went through its own design review and one correction pass. **This almost exactly matches a Stage-1 household-simulator design request repeated independently later (see note below) — read this PR before commissioning that work again.** |
| **#20** | `docs/rename-scout-repo-to-tolliver` | Docs: update app repo references to `Patevan9/Tolliver` | 2026-12-05 | 6 Markdown files (`CLAUDE.md`, `README.md`, `SCOUT_AI_CHARTER.md`, `SCOUT_AI_STATUS.md`, `docs/teacher-model-transfer.md`, `lab/README.md`) updated to the new app-repo name; deliberately leaves all dated historical records unchanged. |
| **#22** | `docs/anthropic-training-terms-note` | Research log: Anthropic terms on training with Claude outputs | 2026-12-31 | One append-only `RESEARCH_LOG.md` entry quoting Anthropic's current Usage/Consumer/Commercial Terms on training on Claude's outputs — conclusion: none of the three restricts using Claude to write/evaluate/fine-tune open models, but records a DESIGN IDEA that Claude-written material (including the PR #19 household cases) stays evaluation-only, never training data, without Anthropic's prior authorization. Implies someone is now actively considering a real fine-tuning step — re-check terms before any training work. |

**A near-duplicate request was made independently of PR #19's own session:**
on 2026-12-31, a fresh request for a desktop-only fictional-household "Tolliver
AI Lab" Stage 1 design — same goal, same excluded systems
(`Patevan9/Scout`/`tolliver-core`/Android/real TruthDb/Habit Store/cameras/
mics/device controls/production llama.cpp), same core invariant list, same
file shape (world file, case file, invariant/expected-outcome file, future
runner interface with no model integration), same 15–25 case-count target —
was raised in conversation with Claude **before** checking whether this
already existed. It does: **PR #19 already is this**, down to matching
invariant coverage (scheduled≠occurred, capability≠successful action,
evidence≠truth, model-proposes/Tolliver-owns, identity≠authority /
context-selection≠disclosure-authorization, unknown/uncertain
representability) and a case count in the requested range. **Before building
a second version of this, read PR #19 and decide whether to review/revise it
instead of commissioning a duplicate.** This entry exists specifically so a
future session catches this before redoing the work a third time.

## Research-priority snapshot (from the 2026-10-09 recovery/re-ranking pass)

Full ranking and rationale: `RESEARCH_LOG.md`, 2026-10-08 entry; durable
backlog: `SCOUT_AI_RESEARCH_IDEAS.md` (**26 OPEN entries** as of current
`main` — verify directly, don't trust this number if PR #18 has since
merged).

- **HIGH — speaker-attributed utterance evidence / speaker identity
  boundary.** Concrete problem: no frozen Tolliver representation for "who
  said what" at a session-local level without falsely converting a detected
  speaker track into a known household identity; the model must never own
  that binding. Strongest live research pressure on file.
- **MEDIUM** — context-assisted speech interpretation without memory
  contamination; streaming conversational lifecycle semantics.
- **CORROBORATION ONLY** — ADM-Planner (pending merge in #18).
- **WATCH** — EmbeddingGemma 2, Snapdragon Hexagon NPU/llama.cpp
  acceleration, K2 Horizon 0.9B, MiniCPM5-2B (pending merge in #18 for the
  first three).
- **PARKED / NO BUILD** — Imajev-2B, Liquid d1 (guardrails only, no
  investigation — see `RESEARCH_LOG.md`, 2026-12-31 entry), Noema 1.5 4B
  Fast/Deep (training-methods interest only, no model adoption — same
  2026-12-31 entry).
- **CLOSED (settled role)** — `Qwen2.5-1.5B-Instruct Q4_K_M` remains
  Tolliver's stable conversational reference. No model replacement
  authorized by anything in this file.
- **Flagged, not placed** — YahYah – The Portrait, Loona/GPT-style
  multimodal companion lessons (one-line descriptions only; need a dedicated
  documentation pass before ranking).

## Historical: Benchmark Profile v1 (2026-08-28/29) — compressed

TinyLlama's and Qwen2.5-1.5B-Instruct's first full 9-fixture RAW baseline
runs (fixtures B1, B2, B3, C2, C3, D1, D2, D3, F1) were independently
reviewed and accepted as faithfully recorded raw evidence, then scored:
**tied 7 PASS / 2 FAIL each**, differing failure profiles (TinyLlama
uniquely fails D3; Qwen uniquely fails B2; both fail F1, `SIMULATED_FUTURE`).
Teacher/reference evidence for Qwen3-8B-Q8_0 was also recorded (Non-Thinking
7/2, Thinking 9/0) — not a Benchmark Profile v1 run, not a leaderboard entry,
not a candidate-model evaluation. None of this selects any replacement
model. Full step-by-step implementation history (Canonical Context Renderer,
`TinyLlamaBackend`, `QwenAdapter`, the generation-settings correction) is
preserved in `RESEARCH_LOG.md` and each commit's own message — not
reproduced here; this file no longer needs to carry that level of detail for
a reader to orient.

## App-side work (reference-only, tracked in its own repo, not duplicated here)

- `Patevan9/Tolliver` (formerly `Patevan9/Scout`) PR #92 — narrow deterministic
  named-entity fact recall — merged.
- GitHub Actions `android-build.yml` was updated to upload the debug APK as
  an artifact (`scout-debug-apk`, 14-day retention) so Patrick can build and
  test from his Fold 7 without routinely opening Android Studio. Verified
  working 2026-11-03 — build, unit tests, and both upload steps succeeded.
- Per this repo's own hard boundary, app-repo work is referenced here only
  when relevant to this research track, never duplicated in detail.

## Unresolved questions (compressed; full detail in `RESEARCH_LOG.md`)

- The speaker-attribution representation question above — now the
  highest-priority open question on file.
- What a real Working Memory design should look like.
- `memory_habit_payload` and empty `simulated_vision_payload.detections`
  still have no approved rendering schema in the Canonical Context Renderer
  (raises `RendererError` rather than guessing — see ADR-0006).
- How to fairly scope a C3-style retention-verification RAW fixture, given
  the Lab Runner has no persistence/action interface to check a spoken claim
  against.
- Whether ADM-Planner's field-specific write-authority principle should ever
  become an explicit, generalized Tolliver rule — deferred until Tolliver has
  a real action/actuator execution path (see #18, pending).
- Re-check Anthropic's terms before any real fine-tuning step (see #22,
  pending).

## Next safest step

**Not yet authorized; this file does not decide it.** Immediate priorities as
of this refresh, in order: (1) resolve the PR #19 duplication — review and
either merge, revise, or explicitly supersede it before any new household-
simulator design work proceeds; (2) get PRs #18, #20, and #22 independently
reviewed and merged or corrected — none should sit open indefinitely without
someone checking whether they still reflect current intent; (3) decide
whether the speaker-attribution research question is ready for its own small,
explicitly-scoped future experiment design (not authorized by this file).

## How to independently verify this checkpoint

Do not trust the prose above (or any conversation history) as ground truth —
verify it directly against the repository.

- **Current `main` HEAD** (before this file's own commit): `git rev-parse
  main` — compare against `e0c2583672c06c5e1875d1463304ece50e3a17f6`.
- **Open PR count and contents**: `gh api repos/Patevan9/scout-ai-research/pulls?state=open`
  — should show #18, #19, #20, #22 (plus this file's own PR) as of this
  commit; compare against the table above.
- **OPEN research-idea count**: `grep -c '\*\*Status:\*\* OPEN'
  SCOUT_AI_RESEARCH_IDEAS.md` — this file claims 26.
- **Whether the app repo rename is reflected in this repo's other docs**:
  `grep -rn "Patevan9/Scout" CLAUDE.md README.md SCOUT_AI_CHARTER.md` — as of
  this commit, all three should still say `Patevan9/Scout` (PR #20 fixes
  this, unmerged).
- **Whether the robot-safety policy exists**: `cat AGENTS.md` — should exist
  and be referenced from `CLAUDE.md`.
- **Whether Model-Swap Continuity V1 is still frozen**: `git log --oneline --
  benchmarks/experimental/2026-09-18-model-swap-continuity-v1-design.md
  benchmarks/results/2026-09-19-model-swap-continuity-v1-*.json` — should show
  no commits after the original freeze/raw/scoring PRs (#9–#11).

If any of these disagree with what this document says, **the repository is
the source of truth, not this file** — flag the conflict rather than
proceeding on a stale claim.

---

Patevan / Patevan AI Research
Copyright © 2026 Patrick Evan Lippy. All rights reserved.
