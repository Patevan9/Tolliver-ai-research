# Patevan AI — Current Status

**This is the handoff document.** Read this first in any new Claude or ChatGPT
session on Patevan AI / Tolliver AI Research — it should be enough to recover
where the project stands without needing prior conversation history. Keep this
concise; update it only at meaningful milestones or before a long-conversation
handoff, not after every message (see Handoff Rule below).

**Last updated: 2026-12-31** — comprehensive refresh after this file sat
unupdated since 2026-08-31 while four months of research, several merged
documentation PRs, and a robot-safety policy accumulated without it. This
same refresh pass also independently reviewed and merged all four PRs that
were open at once (#18, #19, #20, #22) — one real bug was caught and fixed
along the way: PR #20 would have silently deleted the robot-safety pointer
from `CLAUDE.md` if merged without checking. **Zero PRs are open as of this
commit.** See "Current project phase" below for what each contained.

---

## Repository boundary — always in force

- **`Patevan9/scout-ai-research`** (this repo) — where all Patevan AI /
  Tolliver AI research, design, and documentation lives. **This repo itself
  was also renamed, to `Patevan9/Tolliver-ai-research`** (confirmed live on
  GitHub; the old name still resolves via GitHub's redirect).
- **The real app repository was renamed from `Patevan9/Scout` to
  `Patevan9/Tolliver`** at the GitHub level. **Reference-only** either way:
  read it to verify claims about real architecture and real problems; never
  modify, branch, commit, or open a PR against it from this research track.
  Current app development always takes precedence and is never interrupted
  for this track. **This repo's own docs are now caught up to the rename**
  (`CLAUDE.md`, `README.md`, `SCOUT_AI_CHARTER.md`, `docs/teacher-model-
  transfer.md`, `lab/README.md` all updated, PR #20, merged). Dated
  historical records (`RESEARCH_LOG.md`, dated `SCOUT_AI_RESEARCH_IDEAS.md`
  entries, ADRs, old experiment designs, benchmark results) correctly keep
  the old name — that was true when they were written and should not be
  rewritten.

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

**A real, repeated risk, demonstrated during this refresh: multiple separate
Claude Code sessions have been working in this repository in parallel, each
starting from whatever `main` looked like when they began, each unaware of
the others' open branches.** Four documentation PRs (#18, #19, #20, #22) were
open at once at one point, none aware of the others — and PR #20 would have
silently deleted the robot-safety pointer from `CLAUDE.md` if merged without
checking (it was cut before PR #21 added that pointer; caught and fixed
before merging). **Before starting any new design or investigation, check
"Open work awaiting review" below and the live open-PR list — do not assume
a topic is untouched just because this file doesn't mention a finished
result for it.**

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
- **The Tolliver AI Lab household simulator Stage 1** (#19, merged
  2026-12-31) — a fictional, desktop-only, non-executable test household
  under `lab/household_sim/`. See "Household simulator (new)" below.
- **The app-repo rename, `Patevan9/Scout` → `Patevan9/Tolliver`, was
  synced into this repo's own docs** (#20, merged 2026-12-31) — `CLAUDE.md`,
  `README.md`, `SCOUT_AI_CHARTER.md`, `docs/teacher-model-transfer.md`,
  `lab/README.md`.
- **An Anthropic training-terms research note** (#22, merged 2026-12-31) —
  `RESEARCH_LOG.md` entry recording that none of Anthropic's Usage/Consumer/
  Commercial Terms restricts using Claude to write/evaluate/fine-tune open
  models, with a DESIGN IDEA that Claude-written material (including the
  household-simulator cases above) stays evaluation-only, never training
  data, without Anthropic's prior authorization.
- **The Liquid d1 and Noema 1.5 guardrail/parked notes, and this file's own
  first refresh** (#23, merged 2026-12-31).
- **The ADM-Planner architectural comparison, and six previously-
  undiscussed research subjects reconciled into tracking notes** (#18,
  merged 2026-12-31) — ADM-Planner: **CORROBORATION / NO BUILD** (static/
  dynamic memory split, bounded K=8 retrieval, field-specific update
  arbitration, non-rewriting audit log all corroborate existing Tolliver
  boundaries; one lesson kept for *future* action/execution research: write
  authority over different state fields belongs to different evidence
  sources, never to the model directly). The six subjects: Imajev-2B and
  Liquid d1 (bounded/typed decision models, PARKED/NO BUILD), EmbeddingGemma
  2 (local semantic retrieval, "retrieval ≠ memory ≠ truth"), K2 Horizon
  0.9B (training/distillation methodology, no integration), Snapdragon
  Hexagon NPU/llama.cpp acceleration (WATCH); YahYah and Loona are logged
  with only a one-line description each, explicitly flagged as needing a
  dedicated documentation pass before placement.

**Zero PRs are open as of this file's commit.** Nothing here should be
treated as a permanent blocker to starting new work.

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

## Household simulator (new, merged 2026-12-31)

`lab/household_sim/` is a fictional, desktop-only, non-executable test
household — "a flight simulator for Tolliver's intelligence." Completely
separate from `lab/fixtures/` and Benchmark Profile v1; not connected to
`Patevan9/Scout`/`Patevan9/Tolliver`, `tolliver-core`, Android, real
TruthDb/Habit Store data, cameras/microphones, device controls, or
production llama.cpp. Five files: `README.md` (purpose/boundaries),
`invariants.md` (8 invariants INV-1…INV-8, each tied to a demonstrated
Tolliver problem, PASS/FAIL/NEEDS_REVIEW verdicts, reported per-invariant
never blended), `world/house_alpha.yaml` (one frozen fictional household,
`unknown` is a first-class value), `cases/stage1_cases.yaml` (23 cases,
H01–H23, 3 control cases, every case `world_after: unchanged`), and
`runner_contract.md` (a future Stage-2 runner described in words only — no
code, no model run; correctly identifies that the existing
`fixture_schema.py` only accepts boolean `capability_availability` values,
so an approved three-state projection must be designed before these cases
can go through the existing renderer). Independently reviewed in full
before merging; no blocking issues found. **Stage 2 (a real runner, model
integration, the three-state capability projection) is not authorized by
this entry.**

**If anyone — human or a future session — is ever asked to design a
desktop-only fictional-household "Tolliver AI Lab" test harness again:
this already exists. Point them at `lab/household_sim/` first.** That
exact design request was raised independently in conversation on
2026-12-31, before checking whether it already existed — it did, almost
exactly. This note exists so that mistake isn't repeated a third time.

## Open work awaiting review

**None. Zero open PRs as of this commit** — confirm with `gh api
repos/Patevan9/scout-ai-research/pulls?state=open`. Every PR mentioned
elsewhere in this file (#18, #19, #20, #22, #23) has been independently
reviewed and merged. The parallel-sessions risk described above under
"Review workflow" is a lesson from *how this refresh pass went*, not a
description of current open work — re-read it if a new session opens
another PR before checking this file first.

## Research-priority snapshot (from the 2026-10-09 recovery/re-ranking pass)

Full ranking and rationale: `RESEARCH_LOG.md`, 2026-10-08 entry; durable
backlog: `SCOUT_AI_RESEARCH_IDEAS.md` (**26 OPEN entries** as of current
`main` — verify directly).

- **HIGH — speaker-attributed utterance evidence / speaker identity
  boundary.** Concrete problem: no frozen Tolliver representation for "who
  said what" at a session-local level without falsely converting a detected
  speaker track into a known household identity; the model must never own
  that binding. Strongest live research pressure on file.
- **MEDIUM** — context-assisted speech interpretation without memory
  contamination; streaming conversational lifecycle semantics.
- **CORROBORATION ONLY** — ADM-Planner (merged, #18).
- **WATCH** — EmbeddingGemma 2, Snapdragon Hexagon NPU/llama.cpp
  acceleration, K2 Horizon 0.9B, MiniCPM5-2B.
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
  a real action/actuator execution path (recorded, `RESEARCH_LOG.md`,
  2026-10-08 — PR #18, merged).
- Re-check Anthropic's terms before any real fine-tuning step (recorded,
  `RESEARCH_LOG.md`, 2026-12-31 — PR #22, merged).
- YahYah – The Portrait and Loona/GPT-style multimodal companion lessons
  still need a dedicated documentation pass before either can be placed
  under an existing `SCOUT_AI_RESEARCH_IDEAS.md` entry or ranked.

## Next safest step

**Not yet authorized; this file does not decide it.** With all four
previously-open PRs merged and zero open PRs remaining, the queue is clear.
Candidates, in order of how well-grounded each already is — none of these
are started by this file:

1. **Design (not run) the smallest speaker-attribution-without-identity-
   invention experiment.** Already sketched in the merged Qwen review
   (`RESEARCH_LOG.md`, 2026-09-23): synthetic, session-local "Speaker A" /
   "Speaker B" labels, testing whether a model can reason about who said
   what without inventing that either is Patrick, Diana, Elijah, or another
   known person unless independent identity evidence is supplied. This is
   the highest-priority open research question on file and the most
   "ready" one to scope next.
2. **A dedicated documentation pass for YahYah – The Portrait and Loona** —
   both currently sit as one-line descriptions only; neither has enough
   evidence on file to rank or place.
3. **Decide whether to revisit MiniCPM5-2B, EmbeddingGemma 2, Snapdragon
   Hexagon NPU, or K2 Horizon 0.9B with real investigation** — all four are
   currently WATCH/tracking-only, per the standing rule: no architecture or
   evaluation without concrete demonstrated pressure.

## How to independently verify this checkpoint

Do not trust the prose above (or any conversation history) as ground truth —
verify it directly against the repository.

- **Current `main` HEAD** (before this file's own commit): `git rev-parse
  main` — compare against `709bc13882d65edd7508f750dd0f961c5f92ff92`.
- **Open PR count and contents**: `gh api repos/Patevan9/scout-ai-research/pulls?state=open`
  — should be empty as of this commit. If it isn't, something new has
  opened since this refresh — read it before assuming it's redundant.
- **OPEN research-idea count**: `grep -c '\*\*Status:\*\* OPEN'
  SCOUT_AI_RESEARCH_IDEAS.md` — this file claims 26.
- **Whether the app repo rename is reflected in this repo's other docs**:
  `grep -rn "Patevan9/Scout" CLAUDE.md README.md SCOUT_AI_CHARTER.md` — as of
  this commit, none of the three should match (PR #20 fixed this, merged).
- **Whether the household simulator exists**: `ls lab/household_sim/` —
  should show `README.md`, `invariants.md`, `world/`, `cases/`,
  `runner_contract.md` (PR #19, merged).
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
