# Phase 1 — Behavioral Contract Status

**Upstream baseline:** `magenta/magenta-realtime@adac8156e32696298a608349cbe8e8232fcef6c1`  
**Phase branch:** `phase1/frozen-behavior-contract`  
**Predecessor:** Phase 0 draft PR #4

## Completed in this phase

- [MRT2 parity contract](../contract/parity_mrt2.md): source-derived reference inputs, two-step teacher-forced comparisons, fp32 numerical gate, and fixture requirements.
- [MRT3 A2A parity contract](../contract/parity_mrt3_a2a.md): separate forced-token and temporal/depth parity surfaces, streaming behavior, CFG conditioning, and chunk equivalence.
- [C++ / Apple Silicon runtime boundary](../contract/runtime_boundary.md): frame geometry, threading ownership, ring-buffer behavior, MLX artifact/state boundaries.
- [Golden fixture protocol](../fixtures/README.md): capture procedure, metadata custody, and no-placeholder policy.

## Important source findings recorded

- Both pinned parity tests set `_ATOL = 1e-3` and `rtol = 0`; their comments describe tighter observed errors below roughly `1e-4`. The executable assertion value is the active gate.
- MRT2 parity test defaults to `mrt2_small` and captures two streaming steps.
- MRT3 A2A parity test defaults to `mrt3_base`, captures three steps, and explicitly notes it is not enabled in upstream GitHub Actions because of its checkpoint/reference-data requirements.
- The A2A guide documents arbitrary chunk lengths, carry-over of leftover samples, passing `A2AStreamState` between calls, and whole-track/chunked equivalence.
- The C++ public headers define 48 kHz stereo, 25 Hz, 1,920 samples per channel per frame, and a single-producer/single-consumer ring-buffer contract.

## Not completed / still blocking

The written behavioral contract is frozen at revision 1.0 based on source inspection. The full Phase 1 golden-fixture deliverable is **not complete**:

- MRT2 golden arrays: NOT CAPTURED.
- MRT3 A2A golden arrays: NOT CAPTURED.
- Checkpoint provenance and SHA-256: NOT VERIFIED.
- Runtime environment capture: NOT RUN.
- Baseline parity execution: NOT RUN.

These are not represented as successful tests. Phase 0's Nanolize host, sandbox, Apple Silicon/MLX, and checkpoint prerequisites remain unresolved. No rewrite may begin until these are cleared and fixture capture is completed.

## Verification record

- Pinned source files retrieved and Git blob IDs recorded: YES.
- Contract text reviewed against pinned source excerpts: YES.
- Fixture generation: NOT RUN.
- MRT2 parity test: NOT RUN.
- MRT3 A2A parity test: NOT RUN.
- C++ build/runtime tests: NOT RUN.
- Nanolize invocation: NOT RUN.

Phase 1's source-derived specification work is complete; fixture capture remains an explicit release gate.
