# Magenta RealTime Contract and Nanolization Acceptance

Status: **contract documented; implementation parity NOT ESTABLISHED**

Upstream repository: `magenta/magenta-realtime`  
Pinned upstream commit: `adac8156e32696298a608349cbe8e8232fcef6c1`  
Target repository: `ljrseals-dev/magenta-realtime-nanolized`

This document freezes the observable upstream contract that a future Nanolize rewrite must preserve or explicitly change. It is not evidence that Nanolize ran, that source files were imported, or that the target builds.

## 1. Source evidence

All source references below are pinned to the commit above.

| Source | Git blob SHA-1 | Contract evidence |
|---|---|---|
| [core/README.md](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/README.md) | `ccb0e1d78369fd059a27b0d9b0e770ab657c0716` | Architecture, platform support, model assets, MLX runtime behavior |
| [realtime_runner.h](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/include/magentart/realtime_runner.h) | `e1a6558ecca8c8e0ed2bce0a536ef432864e5c0d` | Audio callback, inference thread, parameters, lifecycle, prompt API |
| [ring_buffer.h](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/include/magentart/ring_buffer.h) | `78605a31c3042bc0d60ed73555b482d63c06c756` | SPSC ownership, atomics, underflow, reset constraints |
| [docs/testing.md](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/docs/testing.md) | `498417c077eb024b000fa26193baa432c2fb627a` | Upstream Python correctness and parity test commands |
| [docs/benchmark.md](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/docs/benchmark.md) | `48f7c2666d72c54ec9d7833b79d022db925f1d89` | Native MLX benchmark procedure |
| [pyproject.toml](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/pyproject.toml) | `6ea5d5a40d2edeb0a69be37a1c9c6137f9aca2f7` | Python version and dependency metadata |

These are Git blob SHA-1 identifiers, **not** SHA-256 content attestations. A target-side SHA-256 manifest remains required after a clean checkout.

## 2. Runtime and audio contract

The implementation must preserve or explicitly account for all of the following:

1. The realtime runner uses a dedicated inference thread; generation is nominally 25 Hz.
2. The audio callback consumes stereo audio from ring buffers and must support arbitrary host block sizes.
3. The callback entry point is `read_audio_stereo(..., blocking=false)`. Blocking mode is for offline rendering only and must never be used in the realtime callback.
4. The callback path must not acquire general-purpose locks or allocate memory. Ring-buffer cursor synchronization uses acquire/release semantics for the peer cursor and relaxed access for the local cursor.
5. Each ring buffer is strictly single-producer/single-consumer. Multiple producers or consumers violate the contract. Reset only while both sides are quiescent.
6. On underrun, the requested output region is zero-padded and the call reports failure; dropped-frame metrics remain observable.
7. Preserve volume/mute/bypass smoothing, MIDI gate envelope behavior, prompt-surface blending, prefill/silence behavior, reset semantics, latency reporting, recording, and metrics.
8. Lifecycle operations are serialized and belong on the UI/controller side, not the audio callback.
9. Preserve the upstream GPU-idle mitigation unless a measured benchmark justifies changing it.
10. Long-running MLX inference must preserve the documented Objective-C autorelease-pool draining behavior.

## 3. Known upstream placeholder: audio prompt loading

The pinned `RealtimeRunner::set_audio_prompt(int index, const std::string& path)` implementation is explicitly a placeholder: for a nonempty path it writes a deterministic fake embedding rather than decoding the supplied audio.

This must not be mistaken for working audio-prompt ingestion. Before claiming functional parity, the target must either:

- implement actual file decode, resampling, and forwarding through `set_audio_prompt_samples`, with tests; or
- reject/disable the path-based prompt operation explicitly and document the compatibility change.

Silently retaining fake embeddings is not acceptable as a completed feature.

## 4. Model and platform requirements

The upstream README documents a macOS 14+ / Apple Silicon arm64 path, Xcode command-line tools, and CMake 3.27 or newer. Linux MLX is described as untested; Windows is not expected to work.

The required model package includes the `.mlxfn` transformer and `musiccoca/` assets, including the text encoder, pretrained vector quantizer, audio preprocessor, music encoder, and SentencePiece model.

A Linux build, CPU fallback, alternative inference backend, or cross-platform claim is a separate compatibility target and requires its own evidence. Do not imply upstream support where the pinned README does not.

## 5. Required acceptance sequence

### Gate A — source identity and provenance

- [ ] Obtain a clean checkout of the exact pinned upstream commit.
- [ ] Record `git rev-parse HEAD`, `git status --porcelain`, submodule state, and Git LFS state.
- [ ] Generate SHA-256 hashes for every imported source, fixture, and model asset; record paths, sizes, and provenance.
- [ ] Preserve license notices and upstream attribution.
- [ ] Do not include model weights, checkpoints, or audio fixtures in a source-only import without an explicit scope decision.

### Gate B — frozen behavior baseline

- [ ] Run upstream correctness tests in a supported environment.
- [ ] Preserve existing reference/oracle files and their hashes before testing.
- [ ] Do not run `scripts/generate_test_reference.py` as part of an ordinary parity check; oracle regeneration requires a separate, reviewed provenance decision.
- [ ] Record exact commands, environment, outputs, and exit codes.
- [ ] Capture deterministic audio/MIDI fixtures covering callback block sizes, underrun/zero-padding, prefill, reset, MIDI gate, prompt blending, and parameter smoothing.

### Gate C — Nanolize execution

Requested profile: `scope=all unattended=on performance=on untested=keep`.

- [ ] Record Nanolize package version and source commit.
- [ ] Record agent runner/version and sandbox configuration.
- [ ] Record exact Nanolize command, generated run directory, branch, and commit.
- [ ] Preserve untested behavior rather than deleting it or fabricating passing tests.
- [ ] Review every generated diff; no automatic merge.

### Gate D — parity and performance

- [ ] Build the original and rewritten implementations in the same supported environment.
- [ ] Run the same frozen fixtures against both.
- [ ] Compare audio output, MIDI/control behavior, latency, underrun behavior, and deterministic repeatability.
- [ ] Verify realtime callback has no blocking locks or heap allocations using appropriate instrumentation.
- [ ] Run upstream parity tests without modifying oracle data.
- [ ] Run benchmark procedures with recorded hardware, software, model, warm-up, and measurement settings.
- [ ] Document each deviation as an explicit contract change with rationale and test evidence.

### Gate E — repository acceptance

- [ ] `make lint` — exact output and exit code recorded, or marked NOT RUN.
- [ ] `make test` — exact output and exit code recorded, or marked NOT RUN.
- [ ] Required CI runs complete successfully for the exact PR head SHA.
- [ ] No merge while required CI is missing, pending, or failing.
- [ ] Record branch, head SHA, base SHA, PR, and CI run IDs.

## 6. Upstream test and benchmark commands

From the pinned upstream repository:

```sh
pytest -s tests/test_musiccoca.py
pytest -s tests/test_gptq.py
pytest -s tests/test_prefill_correctness.py

# Parity only after reference fixtures and their provenance are frozen:
pytest -s tests/test_bitlevel_parity.py

python scripts/bench_track.py
python scripts/bench_show.py --samples
```

The reference-generation command is intentionally excluded from routine acceptance:

```sh
# Controlled fixture-generation operation only; do not run during ordinary parity:
python scripts/generate_test_reference.py
```

The upstream native benchmark procedure is documented in the pinned `docs/benchmark.md`; it requires the documented MLX/Xcode environment and model path. Benchmark results from a different host or model are not directly comparable.

## 7. Current execution record

As of this document's creation:

- Upstream source inventory exists in the separate M1 inventory PR.
- The pinned source contract has been inspected and recorded above.
- Clean checkout of the pinned source: **NOT RUN / blocked by DNS resolution failure in the available execution environment**.
- Target-side SHA-256 source and model manifests: **NOT RUN**.
- Submodule and LFS verification: **NOT RUN**.
- Nanolize runtime installation and agent execution: **NOT RUN**.
- Source rewrite: **NOT RUN**.
- C++ build and audio parity: **NOT RUN**.
- Benchmarks: **NOT RUN**.
- `make lint` and `make test`: **NOT RUN**.
- No merge is authorized by this document.

## 8. Acceptance rule

A successful rewrite is not defined by a smaller source tree or a successful compile alone. It must preserve the specified externally observable behavior, realtime safety constraints, and deterministic fixtures, or declare and verify an explicit contract change. Unknown, unsupported, and untested behavior must remain labeled as such.
