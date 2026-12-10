# Phase 0 — Prerequisite Verification

**Date:** 2026-12-10  
**Workspace:** `ljrseals-dev/magenta-realtime-nanolized`  
**Target:** `magenta/magenta-realtime`  
**Pinned upstream commit:** `adac8156e32696298a608349cbe8e8232fcef6c1`  
**Audit branch:** `audit/phase0-prerequisites`  
**Base:** `main` at `3b24f7ec799a716ccf82904d8f4483003778e9d0`

## Decision

**Phase 0 is BLOCKED. No Nanolize rewrite is authorized by this report.**

The repository and the current execution environment do not provide evidence that the supported Nanolize host agent, authenticated plugin/MCP integration, isolated execution sandbox, Apple Silicon/MLX runtime, or required model checkpoints are available. These prerequisites must be demonstrated before an actual Nanolize run.

This is a remote GitHub metadata/source-tree inspection. It is not a clean local checkout, host inspection, model download, or runtime test.

## Verified repository facts

| Item | Observed evidence |
|---|---|
| `main` head | `3b24f7ec799a716ccf82904d8f4483003778e9d0` |
| Upstream reference | `adac8156e32696298a608349cbe8e8232fcef6c1` |
| Upstream tree | 478 file blobs |
| Destination tree | 42 file blobs |
| Exact path-and-blob matches with upstream | 38 |
| Same-path files with different blob SHA | `README.md`, `LICENSE` |
| Destination-only files | `docs/NANOLIZATION_READINESS.md`, `magenta-realtime-nanolized-main.zip` |
| ZIP entry size | 120,873 bytes; archive contents were not inspected or validated |
| Model/checkpoint artifacts | No model-weight/checkpoint files were identified in the inspected tree by common checkpoint/export extensions |
| Nanolize execution | NOT RUN |
| Runtime/parity tests | NOT RUN |

The 38 exact matches mean that the current `main` does contain upstream files copied byte-for-byte from the pinned upstream tree. This conflicts with the current README statement that no upstream source files have been copied into the workspace. The repository should not be described as source-free until this discrepancy is resolved.

The presence of a ZIP path in Git does not establish that it is complete, runnable, or an approved release artifact. Its contents and provenance remain unverified.

## Host and runtime prerequisites

| Prerequisite | Status | Evidence needed to clear |
|---|---|---|
| Clean isolated upstream checkout | NOT VERIFIED | Checkout at the pinned SHA; record `git status --porcelain`, commit, submodules, and source manifest |
| Supported coding agent | NOT VERIFIED | Identify supported agent/version and show authenticated execution in the intended host |
| Nanolize plugin/MCP server | NOT VERIFIED | Installation/version/configuration evidence and a successful trivial test repository run |
| Sandbox isolation | NOT VERIFIED | Demonstrate the required sandbox configuration and filesystem/network boundaries |
| Apple Silicon host | NOT VERIFIED | Hardware and macOS version evidence |
| MLX runtime | NOT VERIFIED | Python, MLX, JAX, and compiler/runtime versions plus a minimal import/device check |
| Required checkpoints/exported models | NOT VERIFIED | Exact artifact identifiers, provenance, hashes, and locally accessible paths; do not commit private weights |
| Frozen upstream fixtures | NOT PROVISIONED | Generate only from the unmodified pinned upstream implementation and record SHA-256 manifest |

“NOT VERIFIED” means this execution session has no reliable evidence either way; it does not assert that the user's own machine lacks the prerequisite.

## CI observation

At inspection time, workflow run [48629235818](https://github.com/ljrseals-dev/magenta-realtime-nanolized/actions/runs/48629235818) for the current `main` head was **QUEUED**, not passed. The previous run [48616179439](https://github.com/ljrseals-dev/magenta-realtime-nanolized/actions/runs/48616179439) on `f197a94` concluded **FAILURE**. Neither result is evidence of Nanolize execution or MRT2/MRT3 parity.

## Required actions to clear Phase 0

1. Produce a clean isolated checkout of upstream commit `adac8156e32696298a608349cbe8e8232fcef6c1`; record commit, submodule state, and clean working-tree evidence.
2. Verify the supported agent and Nanolize plugin/MCP integration on a disposable trivial repository, not on Magenta.
3. Verify sandbox isolation and the supported Apple Silicon/macOS/MLX environment.
4. Identify required checkpoint/export artifacts and record provenance and hashes without adding private weights to Git.
5. Resolve the workspace provenance discrepancy: decide whether the 38 upstream-matching files and the uninspected ZIP belong in this audit-only repository. Do not silently delete them or claim they are a completed rewrite.
6. Only after all blockers are evidenced, freeze the original behavior contract and proceed to capability inventory and low-risk slice selection.

## Execution record

- GitHub repository metadata and current `main` ref: INSPECTED.
- Pinned upstream commit and recursive tree: INSPECTED.
- Destination recursive tree and exact path/blob comparisons: INSPECTED.
- Local upstream clone: NOT RUN.
- Nanolize installation or invocation: NOT RUN.
- Agent authentication: NOT VERIFIED.
- Sandbox validation: NOT RUN.
- Apple Silicon/MLX validation: NOT RUN.
- Checkpoint acquisition or loading: NOT RUN.
- Runtime, unit, parity, and performance tests: NOT RUN.
- Implementation rewrite: NOT STARTED.

This report records blockers and observed repository state. It is not a Nanolize result, a runtime certification, or a claim that the workspace is ready to execute.
