# RSIv1

**RECURSIVE SELF-IMPROVEMENT ENGINE** — an agent-agnostic skill that scaffolds and runs a
closed-loop self-improvement research program for **any** generative system: any model family, any
training stack (LoRA/PEFT, full fine-tune, DPO/RLHF, `.cgp` Cognitive Patches, distillation,
direct parameter optimization), and any modality — text, code, image, video, audio, 3D, or hybrids.

The loop is zero-trust by construction: the model proposes training data, an **external deterministic
verifier** admits only what passes, an adapter is trained and fused into a high-precision master,
and promotion happens **iff** an isolated two-benchmark gate passes — otherwise automatic rollback.
Results are honest by construction: every number is `EXECUTED <run-id>` (traceable to a run log) or
explicitly `PENDING`. Never fabricated.

The skill is a self-contained system prompt in [`RSIv1/SKILL.md`](RSIv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe the research objective with **`WHAT <sentence>`**. The skill assesses modality and
   verifiability, then asks up to three clarifying questions if needed.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | Either the frozen protocol executed with results imported verbatim from run logs, **or** a framework-only delivery: machinery verified by labeled MOCK runs, all capability claims marked pending, hypotheses pre-registered. |
| `BURNOUT-000: GATE_COLLAPSE` | The gate never promotes after bounded retries, rollback is broken, or a claim would require unverified data or fabricated numbers. |

   Optional commands: **`AUDIT [scope]`** (integrity / protocol / claims / secrets) and
   **`RUN <arm>`** (execute arm A/B/C of the frozen protocol on a provisioned host).

---

## The loop (ports, not products)

```text
M_t → GENERATE → VERIFY → MIX (anchors) → ADAPT → MERGE (master precision) → EXPORT
                                                                      ↓
M_{t+1} ← PROMOTE ← GATE ← EVALUATE (B_target / B_general) ←────────────┘
              └── rollback + log + bounded adjustment on gate failure ──┘
```

Three invariants are enforced in code and CI, never by convention:

- **Precision** — the master artifact always lives at master precision (e.g. FP16/BF16 safetensors).
  Adapters fuse into the master; only the fused master is quantized/exported. Drift is measured
  per generation and logged.
- **Verification** — 100% of synthetic training items pass an external deterministic verifier
  (execution sandbox + hidden tests for code; schema/constraint/signal validators for other
  modalities). Fail-closed: anything unverified is discarded and counted.
- **Promotion** — promote iff `B_target` improves by more than ε **and** `B_general` regresses by
  no more than δ. Failure ⇒ automatic artifact-level rollback, failure-mode logging, one bounded
  retry, then stop the arm.

Every claim of "recursion works" requires the pre-registered three-arm ablation at equal compute:
**A** recursive loop, **B** non-recursive single-shot, **C** unverified loop (collapse exhibit).

---

## Research program scaffold (two repos)

`INIT` scaffolds a research repo (source of truth) and a code repo (executable pipeline):

- **Research repo:** README (deliverables + honest status), `MISSION.md` (binary done: verified run
  *or* honest park), `HUD.md` (IRA / Circuit Delta / Hallucination Debt), technical report with
  executed-vs-pending sections, frozen `experiments/PROTOCOL.md`, provenance-labeled
  `experiments/RESULTS.md`, `FAILURES.md`, `ANCHORS.md`, ADRs, and an arXiv-ready LaTeX paper
  built by CI.
- **Code repo:** one module per port (generator, verifier, replay, adapter, merger, evaluator,
  gate, metrics), frozen benchmarks, verifier-passing anchors, `mock_e2e` (labeled MOCK, promote
  **and** rollback paths), `run_generation`, `run_ablation`, anchor checks, unit tests.
- **CI:** code tests + mock e2e; TeX build + arXiv tarball; SemVer-tag-only releases (framework-only
  releases marked pre-release) attaching the PDF and artifacts for Zenodo DOI archiving.

### No hardcoded identifiers — secrets-rendered placeholders

Committed files contain **tokens only** (`@@ZENODO_DOI@@`, `@@ARXIV_ID@@`, `@@AUTHOR_ORCID@@`, …).
Values are supplied by **GitHub Actions secrets/variables** and rendered into build artifacts at
release time by a committed, value-free render script — never committed back, never echoed in logs.
A CI integrity scan fails the build if a DOI-, ORCID-, email-, or IP-shaped literal appears in any
committed file. Provider tokens follow the [SECv1](https://github.com/agentic-framework-skills/SECv1)
zero-exposure pattern (`export NAME=$(sed|cat ...)` + stdin sync).

---

## Architecture diagram

```text
        ┌────────────── RSI LOOP (t = 0..N-1) ──────────────┐
        │                                                    │
  M_t ─▶ GENERATE ─▶ VERIFY ─▶ MIX anchors ─▶ ADAPT (ΔW_t)   │
          (proposes)  (external deterministic verifier)     │
                    │                          │            │
                    │                    MERGE (master      │
                    │                     precision only)   │
                    │                          │            │
                    │                    EXPORT (drift-logged)
                    │                          │            │
                    └────── EVALUATE B_target/B_general ────┘
                                   │
                    GATE: promote iff +ε / ≥ −δ ──▶ M_{t+1}
                              └─ fail: rollback + adjust + retry×1
  Research repo (protocol/results/paper) ◀──logs──▶ Code repo (pipeline)
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- Two target repositories (research + code) in your organization, with GitHub Actions available.
- For empirical runs: a provisioned host for the chosen stack (e.g. GPU for training). Without one,
  the skill delivers the honest framework-only state — machinery verified by MOCK runs, empirics
  pre-registered and marked pending. It will not invent numbers to fill the gap.
- Actions secrets/variables configured for the placeholder tokens (DOI, arXiv ID, ORCID, …) before
  the first release render.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/RSIv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/RSIv1
# Global / across agents
npx skills add agentic-framework-skills/RSIv1 -g --all
```

### Or load directly

Drop the contents of [`RSIv1/SKILL.md`](RSIv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>        # describe the RSI objective (modality, capability, constraints)
INIT                   # freeze protocol, scaffold both repos, wire CI, verify mechanics
AUDIT [scope]          # integrity | protocol | claims | secrets → AUDIT-REPORT.md
RUN <A|B|C>            # execute one ablation arm on a provisioned host (post-INIT)
```

Example:

```
WHAT recursive self-improvement for a code-generating model on verifiable algorithmic tasks
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or `BURNOUT-000: GATE_COLLAPSE`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Need, modality, collapse threat model, and `VERIFIER_MODE` (deterministic vs advisory). |
| `STAGE-200` | Frozen, versioned protocol: hypotheses, falsifiers, arms A/B/C, ε/δ, seeds, benchmarks. |
| `STAGE-300` | Port architecture mapped to the chosen stack; master/export formats; ADRs. |
| `STAGE-400` | Two-repo scaffold (research truth + code pipeline) with MISSION/HUD ledgers. |
| `STAGE-500` | CI wiring (tests, mock e2e, TeX, SemVer releases) and secret-placeholder rendering. |
| `STAGE-600` | Mechanics verification: unit tests + labeled MOCK promote/rollback e2e. |
| `STAGE-700` | Real run logs imported verbatim — or the honest framework-only park. |

---

## Repository layout

```text
RSIv1/               # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> Generated research programs (paper repos, code repos, pipelines) are written to **new
> repositories** at `INIT` time via the GitHub API — they are not stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- Reference implementation (`.cgp` Cognitive Patches + `cpm`): <https://github.com/CognitiveOS-Labs/cgp-recursive-self-improvement-research>
- Paper-repo blueprint: <https://github.com/agentic-framework-research/drl-ai-orchestration>
- SPECv1 (RFC 2119 vocabulary): <https://github.com/agentic-framework-skills/SPECv1>
- SECv1 (zero-exposure secret handling): <https://github.com/agentic-framework-skills/SECv1>
- Shumailov et al., *AI models collapse when trained on recursively generated data*, Nature 631 (2024)
- Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, arXiv:2106.09685
- Wang et al., *Self-Instruct*, arXiv:2212.10560 · Zelikman et al., *STaR*, arXiv:2203.14465

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **RSIv1 skill itself is MIT-licensed**. Generated research programs should keep the two-repo
license split (paper text CC-BY-4.0, code MIT) unless the project declares otherwise.
