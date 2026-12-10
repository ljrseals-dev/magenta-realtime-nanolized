# Nanolization Readiness Assessment

**Target:** `magenta/magenta-realtime`  
**Workspace:** `ljrseals-dev/magenta-realtime-nanolized`  
**Assessment date:** 2026-12-10  
**Observed upstream reference:** `adac8156e32696298a608349cbe8e8232fcef6c1`  
**Assessment type:** Static, sampled repository review; not a full source audit  
**Nanolize execution:** NOT RUN  
**Runtime tests:** NOT RUN

## 1. Executive assessment

Magenta RealTime is a viable candidate for a carefully scoped, behavior-preserving simplification effort, but it is **not ready for an unattended whole-repository rewrite** on the evidence collected so far.

The project contains several tightly coupled numerical and real-time boundaries:

- Python inference with JAX and MLX backends.
- MRT2 text/MIDI-steered music generation.
- MRT3 audio-to-audio accompaniment.
- Streaming state and chunk-boundary behavior.
- Exported MLX runtime artifacts and checkpoint-dependent execution.
- A C++ inference library and macOS/Apple Silicon application builds.

The upstream repository already documents substantial parity and benchmark requirements. Those checks must become the frozen contract before any rewrite. A token-count reduction alone is not evidence of correctness.

**Recommendation:** proceed only with a narrow, deterministic, low-dependency capability after a complete checkout and capability inventory. Do not start with the model core, sampling logic, streaming state, model export, or C++ real-time path.

## 2. Evidence inspected

The review fetched and inspected selected upstream files from the default branch:

| Path | What it establishes |
|---|---|
| `.agents/rules/python-dev.md` | Required numerical parity workflow, tracked benchmark workflow, reference-data caveats, and exported-runtime input checks. |
| `.github/pull_request_template.md` | Existing manual verification expectations for MRT2, MRT3, MusicCoCa, prefill correctness, parity, and benchmark samples. |
| `.github/workflows/cli_tests.yml` | macOS 15 CI; MLX environment setup; model export; C++ benchmark compilation/execution; Python tests; example builds. |
| `tests/test_bitlevel_parity.py` | MRT2 JAX-reference versus MLX fp32 parity, teacher forcing, and multi-step comparison design. |
| `tests/test_bitlevel_parity_a2a.py` | Separate MRT3/A2A parity path. |
| `docs/inference.md` | JAX and MLX inference entry points and bulk generation. |
| `docs/audio_to_audio.md` | MRT3 audio input, style/role/CFG controls, stream state, arbitrary chunk lengths, and whole-track/chunked equivalence expectation. |
| `core/README.md` | C++ inference library scope, Apple Silicon/macOS requirements, thread ownership, and real-time runner behavior. |

This is a **sampled review**, not a line-by-line inspection of every source file, dependency, build target, or test. Findings below are limited to the evidence listed above.

## 3. Architecture and rewrite boundaries

### A. Python model and inference layer

**Risk: very high for numerical behavior.**

JAX and MLX are separate execution backends. The upstream parity test compares internal temporal inputs, temporal outputs, and depth logits using JAX-generated reference values. MRT2 and MRT3 have separate parity suites.

Rewrite rule:
- Do not merge backend implementations merely to reduce duplicated source.
- Preserve tensor shapes, dtypes, casting/promotion behavior, state transitions, masking, conditioning, and sampling semantics.
- Treat any changed numerical output as a regression until explained and accepted against a documented tolerance.

### B. MRT2 generation

**Risk: very high.**

MRT2 includes text/audio style conditioning and MIDI-related controls. The parity workflow uses deterministic conditioning inputs and teacher forcing to compare internal model stages across multiple streaming steps.

Rewrite rule:
- Freeze representative text, audio-token, MIDI/note, drum, CFG, and sampling cases.
- Include single-step and multi-step cases.
- Preserve RNG/state semantics and the exact point at which generated tokens become subsequent-frame inputs.

### C. MRT3 audio-to-audio accompaniment

**Risk: very high.**

The A2A documentation defines a streaming contract: waveform input is encoded as a stream; chunks may have arbitrary lengths; leftover samples carry into subsequent calls; the returned state is passed back to continue; and chunked processing is expected to match whole-track processing.

Rewrite rule:
- Keep MRT3 parity independent from MRT2 parity.
- Freeze waveform-to-token behavior, output frame alignment, one-frame encoder delay, stream-state continuity, and whole-track/chunked equivalence.
- Exercise prompt, role, and CFG changes between calls.
- Record sample rate, channel count, chunk boundaries, and output length in each fixture.

### D. Exported MLX runtime

**Risk: very high.**

The upstream development rules explicitly warn that Python parity does not test the exported function. Export inputs must be checked for both sensitivity and backward-compatible configured-value behavior; batch size one and CFG batch sizes greater than one are required where applicable.

Rewrite rule:
- Test the Python model and exported runtime independently.
- Do not assume parity in Python proves export parity.
- Treat export format, input names/shapes, defaults, and batch broadcasting as a public contract.

### E. C++ inference core and macOS applications

**Risk: high; platform-specific.**

The C++ library is a separate consumer-facing runtime with explicit thread expectations. The upstream CI builds the core and example applications on macOS 15 and compiles/runs a C++ benchmark.

Rewrite rule:
- Keep C++ work in a separate stage from Python simplification.
- Preserve audio-thread safety, lock-free ring-buffer assumptions, lifecycle/thread ownership, and autorelease-pool handling.
- Do not claim Linux or cross-platform parity from a macOS-only CI result.

## 4. Existing verification contract

The upstream development rules prescribe these checks after changes affecting model numerics, export, or sampling:

```bash
python scripts/generate_test_reference.py
pytest -q tests/test_bitlevel_parity.py

python scripts/generate_test_reference_a2a.py
pytest -q tests/test_bitlevel_parity_a2a.py

pytest -q tests/test_prefill_correctness.py
```

Tracked benchmark workflow:

```bash
python scripts/bench_track.py
python scripts/bench_track_a2a.py
python scripts/bench_show.py --samples --last 3
python scripts/bench_show.py --a2a --samples --last 3
```

The upstream rules state that the last ten audio samples should match the previous run unless output changes are intentional. They also caution that single-run latency varies by about ±1 ms and recommend alternating old/new exports before declaring a latency regression.

The PR template additionally lists model generation, MusicCoCa, prefill, MRT2/MRT3 parity, and benchmark commands. CI provisions model resources/checkpoints, installs MLX dependencies, runs Python tests with coverage, builds a C++ benchmark, and builds example applications.

**Important fixture caveat:** the upstream rules say `tests/testdata/**/*.npy` is gitignored. Therefore, a clean `git status` does not establish that generated reference data is unchanged or even present. A rewrite pipeline must record fixture provenance and hashes and must not silently regenerate the oracle from the rewritten implementation.

These are documented upstream commands, not commands executed in this environment.

## 5. Nanolize readiness gates

| Gate | Required evidence | Current status |
|---|---|---|
| Pinned source | Clean checkout and exact upstream commit recorded | Partial: commit identified; no local checkout here |
| Complete inventory | Capability list, entry points, call graph, dependencies, state/data boundaries | NOT DONE |
| Supported host agent | Logged-in supported agent with Nanolize plugin/MCP | NOT AVAILABLE here |
| Sandbox | Supported runner isolation and required Linux `bwrap` where applicable | NOT VERIFIED |
| Frozen behavior | Baseline fixtures and reproducible test commands | Partial: upstream tests inspected; fixture set not provisioned |
| MRT2 parity | JAX references and MLX parity pass | NOT RUN |
| MRT3 parity | A2A references and MLX parity pass | NOT RUN |
| Export contract | Input sensitivity/default/backward-compatibility checks | NOT RUN |
| C++ build | macOS 15 build and benchmark pass | NOT RUN |
| Performance | Old/new benchmark comparison and audio sample review | NOT RUN |
| Rewrite verification | Independent author/test/controller results with reviewable diffs | NOT RUN |

**Decision:** no model implementation rewrite should begin until the inventory, host-agent, sandbox, and frozen-behavior gates are satisfied.

## 6. Recommended staged plan

### Stage 0 — Establish the source baseline

- Clone a clean upstream checkout.
- Record upstream URL, exact commit SHA, license, submodule state, and working-tree status.
- Record Python, JAX, MLX, CMake, compiler, and platform versions.
- Enumerate all tests, scripts, CLI entry points, exports, examples, and C++ targets.
- Identify model/resource downloads and ensure no weights or credentials enter Git.

### Stage 1 — Freeze the behavioral contract

- Run the upstream test and parity suite in its supported environment.
- Generate reference fixtures only from the pinned original implementation.
- Store fixture manifests and SHA-256 hashes; document how large or gitignored fixtures are provisioned.
- Capture representative MRT2 and MRT3 output samples.
- Record latency and memory baselines on named hardware.
- Capture whole-track versus chunked-stream equivalence, including irregular chunk sizes.

### Stage 2 — Capability selection

- Build a dependency and call-graph map.
- Select one small, deterministic, low-dependency capability.
- Exclude model numerics, sampling, streaming state, export, checkpoint loading, and C++ real-time code from the first pass.
- Confirm the selected capability has independent tests and no hidden global state before authorizing a rewrite.

### Stage 3 — Controlled Nanolize run

- Run author, test-designer, and controller stages in isolated worktrees/branches.
- Freeze the original behavior checks before rewriting.
- Keep each capability rewrite separately reviewable.
- Reject generated code that weakens, deletes, skips, or regenerates the frozen checks to make them pass.
- Preserve provenance and licensing.

### Stage 4 — Verification and integration

- Run all relevant frozen checks against original and rewritten versions.
- Run full MRT2 and MRT3 parity after any numerical-path change.
- Run export-contract checks after any exported-runtime change.
- Run C++ build/tests only in the supported macOS environment.
- Compare audio samples and old/new latency benchmarks.
- Review all diffs, dependency changes, and license notices.
- Publish a candidate branch and PR; do not merge while checks are missing or failing.

## 7. Explicit non-goals for the first pass

- No whole-repository rewrite in one shot.
- No model-weight conversion or checkpoint rewriting.
- No changes to training data or model architecture.
- No changes to RNG, sampler, CFG, dtype, masking, or streaming state.
- No removal of JAX or MLX backends.
- No C++ rewrite in the first Python capability pass.
- No model weights, checkpoints, exported model binaries, generated audio, or user credentials committed to this workspace.
- No claim of reduced token count, memory, latency, or improved quality without measurements.

## 8. Provenance and attribution

The target is Google's Magenta RealTime repository. Any source copied or adapted from upstream must retain its Apache License 2.0 terms, copyright notices, attribution, and applicable NOTICE material. This assessment does not relicense upstream source and does not imply endorsement by Google or the Magenta maintainers.

Upstream: https://github.com/magenta/magenta-realtime  
Reference commit observed: `adac8156e32696298a608349cbe8e8232fcef6c1`

## 9. Current execution record

- Repository architecture/readiness review: **PARTIAL — sampled static review completed**.
- Full source audit: **NOT RUN**.
- Local checkout/build: **NOT RUN**.
- Nanolize installation: **NOT RUN**.
- Nanolize author/test/controller sessions: **NOT RUN**.
- Unit/integration/parity tests: **NOT RUN**.
- C++ compilation: **NOT RUN**.
- Audio and latency benchmarks: **NOT RUN**.
- Implementation rewrite: **NOT STARTED**.

This report is an initial evidence-based readiness artifact. It is not a certification that the source is defect-free, that Nanolize is compatible with the repository, or that any rewritten code has passed verification.


## 10. M1 source inventory update (2026-12-10)

A recursive Git Trees API inventory was completed against the pinned upstream commit `adac8156e32696298a608349cbe8e8232fcef6c1`.

- Upstream tree SHA: `adac8156e32696298a608349cbe8e8232fcef6c1`.
- Tree response: untruncated.
- Tracked entries: 547 total (478 file blobs, 69 directories).
- Total tracked blob size: 19,137,786 bytes.
- Full path, byte-size, Git blob SHA-1, and mode manifest: `docs/UPSTREAM_SOURCE_INVENTORY.md`.
- Largest asset family includes checked-in `.m4a` demo/preset audio; model weights/checkpoints were not included in this inventory.
- Top-level concentration: `examples/` 366 files; `magenta_rt/` 32; `docs/` 21; `core/` 18; `scripts/` 12; `tests/` 9.

**M1 status: PARTIAL.** The recursive upstream tree and per-file Git object identifiers are recorded. A local clone was attempted but could not complete because this environment failed DNS resolution for `github.com`. Therefore no working-tree cleanliness, submodule/LFS state, SHA-256 file manifest, dependency resolution, or runtime baseline is claimed. Git blob SHA-1 identifiers are object identifiers, not SHA-256 attestations.

The next source-baseline action must run in a network-enabled Git environment: clean clone, checkout the exact pinned commit, verify clean status and submodules/LFS, then produce SHA-256 hashes and provision the original upstream parity fixtures without regenerating them from a modified implementation.
