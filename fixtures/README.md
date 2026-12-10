# Golden Fixture Directory

This directory is reserved for immutable reference fixtures captured from the unmodified upstream checkout at:

`magenta/magenta-realtime@adac8156e32696298a608349cbe8e8232fcef6c1`

**No golden fixture binaries have been captured or copied into this workspace as part of Phase 1.** This README is a capture protocol, not fixture data.

## Required groups

### MRT2

Use the exact model variant and checkpoint selected for the MRT2 contract. The pinned reference generator is `scripts/generate_test_reference.py`; the test is `tests/test_bitlevel_parity.py`.

Expected arrays for each captured step:

- temporal inputs
- temporal outputs
- depth samples
- depth logits

The pinned test defaults to `mrt2_small` and captures two streaming steps.

### MRT3 A2A

Use the exact model variant and checkpoint selected for the A2A contract. The pinned reference generator is `scripts/generate_test_reference_a2a.py`; the test is `tests/test_bitlevel_parity_a2a.py`.

Expected arrays:

- forced output tokens
- temporal inputs and outputs for each captured step
- depth samples and depth logits for the non-forced steps
- windowed depth logits, or sufficient source arrays to reproduce the exact window comparisons

The pinned test defaults to `mrt3_base` and captures three streaming steps. It requires a large checkpoint and reference data and is not enabled in the upstream GitHub Actions workflow.

## Capture procedure

1. Use a clean checkout of the exact pinned upstream commit. Do not generate references from a modified workspace or rewritten implementation.
2. Record `git rev-parse HEAD`, `git status --porcelain`, submodule state, and SHA-256 manifest of relevant source files.
3. Record the exact model registry name, checkpoint provenance, checkpoint SHA-256, and checkpoint license/terms.
4. Record OS version, hardware, Python, JAX, MLX, NumPy, sequence-layers, compiler, and relevant package versions.
5. Run the matching reference generator exactly as documented by the pinned source. Preserve full stdout/stderr and exit status.
6. Run the matching parity test against the generated data and preserve full stdout/stderr and exit status.
7. Compute SHA-256, file size, array shape, dtype, byte order, and NumPy format for every fixture.
8. Store raw artifacts without normalization, re-encoding, lossy compression, or manual editing.
9. Review and sign the manifest before any rewrite is allowed to consume the fixtures.

## Manifest schema

Create `fixtures/MANIFEST.json` only after actual fixture files exist. Each artifact entry must include:

- `path`
- `sha256`
- `size_bytes`
- `shape`
- `dtype`
- `byte_order`
- `model_variant`
- `checkpoint_id`
- `checkpoint_sha256`
- `upstream_commit`
- `generator_path`
- `generator_git_blob_sha`
- `environment`
- `capture_command`
- `exit_status`

Do not create placeholder hashes, pretend arrays, empty .npy files, or synthetic golden data.

## Current status

- MRT2 fixture capture: **NOT RUN**
- MRT3 A2A fixture capture: **NOT RUN**
- Checkpoint provenance and hashes: **NOT VERIFIED**
- Golden fixture manifest: **NOT CREATED**
- Fixture-backed parity: **NOT RUN**

Phase 1 freezes the source-derived written contract. Fixture capture remains a blocking dependency before any Nanolize rewrite or parity claim.
