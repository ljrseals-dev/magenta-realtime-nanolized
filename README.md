# Magenta RealTime — Nanolization Workspace

This repository is the **audit and staging workspace** for evaluating a behavior-preserving Nanolize rewrite of [`magenta/magenta-realtime`](https://github.com/magenta/magenta-realtime).

It is **not a verified Nanolize rewrite or a supported runnable distribution**. No Nanolize rewrite has been executed, and no MRT2/MRT3 runtime parity result has been established.

## Current status

- Upstream reference: `magenta/magenta-realtime`
- Pinned upstream commit: `adac8156e32696298a608349cbe8e8232fcef6c1`
- Workspace purpose: readiness assessment, source staging, provenance tracking, and verification planning
- Nanolize execution: **NOT RUN**
- Runtime tests and MRT2/MRT3 parity tests: **NOT RUN**
- Apple Silicon/MLX and model-checkpoint prerequisites: **NOT VERIFIED**

### Source-provenance note

The current `main` tree contains 38 files whose paths and Git blob hashes exactly match files in the pinned upstream tree. It also contains a 120,873-byte ZIP entry whose contents have not been inspected or validated. These are source-staging artifacts, **not evidence of a Nanolize rewrite or a complete runnable package**. No model weights or checkpoint artifacts were identified in the inspected tree. See [Phase 0 prerequisite verification](docs/PHASE0_PREREQUISITES.md) for the measured inventory and unresolved discrepancy.

## Read first

- [Nanolization readiness assessment](docs/NANOLIZATION_READINESS.md)
- [Phase 0 prerequisite verification](docs/PHASE0_PREREQUISITES.md)

## Non-negotiable preservation gates

1. Preserve Apache-2.0 notices and upstream attribution for any source-derived material.
2. Freeze existing behavior before rewriting; do not infer parity from API similarity.
3. Keep MRT2 and MRT3 verification paths separate.
4. Preserve whole-track versus chunked-stream equivalence, audio frame alignment, MIDI conditioning, and model-specific numerical tolerances.
5. Keep the C++/Apple Silicon runtime boundary separate from Python/JAX/MLX changes.
6. Do not claim tests, parity, benchmarks, or a Nanolize run that were not actually executed.
7. Keep upstream `main` untouched. Work only in this repository and in dedicated branches.

## Intended workflow

1. Obtain a clean, pinned upstream checkout and record its commit.
2. Provision the supported Nanolize host agent, plugin/MCP integration, and sandbox prerequisites.
3. Inventory capabilities and select a narrow first slice.
4. Capture frozen behavior checks and golden fixtures.
5. Rewrite one capability at a time in isolated worktrees.
6. Run the complete applicable parity, correctness, and performance suite.
7. Review diffs and license/provenance, then publish candidate branches and PRs.

A readiness report is not a Nanolize result. The rewritten implementation will only be described as such after a real Nanolize run and independent verification.
