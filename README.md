# Magenta RealTime — Nanolization Workspace

This repository is the **audit and staging workspace** for evaluating a behavior-preserving Nanolize rewrite of [`magenta/magenta-realtime`](https://github.com/magenta/magenta-realtime).

It is not currently a rewritten or runnable copy of Magenta RealTime. The initial deliverable is a source-grounded readiness assessment and an explicit verification plan. No upstream source files, model weights, checkpoints, exported models, or generated audio assets have been copied here.

## Current status

- Upstream reviewed: `magenta/magenta-realtime`
- Upstream reference commit: `adac8156e32696298a608349cbe8e8232fcef6c1` (observed 2026-12-08)
- Target baseline: empty workspace initial commit
- Current work: `audit/nanolization-readiness`
- Nanolize execution: **NOT RUN** — no supported logged-in agent runtime was available in this environment.
- Runtime tests and parity tests: **NOT RUN** — no upstream checkout, Apple Silicon/MLX environment, model checkpoints, or golden reference assets were provisioned here.

## Read first

- [Nanolization readiness assessment](docs/NANOLIZATION_READINESS.md)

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
