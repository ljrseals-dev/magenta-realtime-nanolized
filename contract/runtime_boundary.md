# C++ / Apple Silicon Runtime Boundary Contract

**Contract revision:** 1.0, source-derived  
**Upstream:** `magenta/magenta-realtime@adac8156e32696298a608349cbe8e8232fcef6c1`  
**Primary source headers:** `core/include/magentart/mlx_engine.h`, `realtime_runner.h`, `ring_buffer.h`

This contract records the boundary visible in the pinned C++ public headers. It is not a claim that the runtime has been built or exercised in this workspace.

## 1. Ownership and responsibility

The C++ core is a public inference/runtime layer around MLX. It must not be replaced by a thin Python wrapper or collapsed into a single untyped boundary.

The documented `MLXEngine` pipeline has two stages:

1. MusicCoCa text/audio conditioning to embeddings and quantized tokens (TFLite CPU path).
2. Transformer inference producing stereo audio frames (MLX Metal GPU path).

The public headers hide MLX, TFLite, and SentencePiece implementation details behind a pimpl. Consumers should not be forced to include those implementation headers merely to use the C++ public interface.

## 2. Frame and audio invariants

The pinned public interface defines:

- Sample rate: 48,000 Hz.
- Frame rate: 25 Hz.
- Frame duration: 40 ms.
- Samples per frame: 1,920 per channel.
- Output channels: 2 (stereo).
- The transformer frame output is documented as `[1, 2, 1920]`.

The constants in the header are authoritative for the pinned C++ API. Any change to these values, their ordering, or their conversion to host audio blocks is a contract change.

## 3. Thread ownership

### MLXEngine

- Lifecycle methods such as asset initialization, model loading/unloading, state I/O, and prefill are controller-thread operations and must be serialized.
- `generate_frame` is the inference-thread operation.
- The engine as a whole is not thread-safe.
- Atomic setters/getters for supported sampling, MIDI, and drum parameters are safe to call from any thread according to the header.
- Text prompt setters launch background MusicCoCa encoding; callers observe progress through status getters/callbacks.

### RealtimeRunner

- Lifecycle operations (`load_model`, `unload`, `start`, `stop`) are serialized by an internal mutex and belong on the UI/controller thread.
- `read_audio_stereo` is the audio callback entry point. It is documented as lock-free apart from ring-buffer atomics.
- Parameter setters are documented as atomic and callable from any thread.
- The inference thread generates frames on a 25 Hz cadence.
- Do not perform model loading, allocation-heavy work, file I/O, blocking waits, or mutex acquisition from the audio callback.

These ownership constraints are behavioral requirements, not optimization suggestions.

## 4. Ring-buffer contract

The pinned `RingBuffer` is single-producer/single-consumer:

- Exactly one producer and one consumer.
- Producer writes complete sample blocks; a write fails without partial write if insufficient free space.
- Consumer reads the requested count; on underrun, it zero-fills the remainder and returns false.
- Producer/consumer cursors use atomic acquire/release coordination.
- `reset()` is permitted only while both sides are paused.
- `drain()` advances the consumer to the producer's current write position.
- Physical capacity is 8,192 samples; virtual capacity defaults to 2,048 and is clamped to physical capacity.

A rewrite must preserve the single-producer/single-consumer assumption, wraparound behavior, no-partial-write semantics, underrun zero-fill, and reset/drain safety constraints.

## 5. MLX model and state artifacts

The public C++ API loads exported `.mlxfn` model artifacts. The engine also exposes prefill and state persistence paths, including `.safetensors` state files.

Preserve:

- Model-load and unload lifecycle semantics.
- Prefill from waveform and from raw frame-major RVQ tokens.
- Prefill's documented trimming and state-checkpoint behavior.
- Explicit reset semantics: reset returns to the current reset target, which may have been changed by successful prefill or state loading.
- Save/load state asymmetry: saving dumps the live state; loading populates the reset target, and a subsequent reset applies it.

The exact artifact schema and internal MLX APIs must be taken from the pinned implementation and runtime fixtures before any rewrite touches these areas.

## 6. Objective-C / Metal resource boundary

The realtime runner's implementation documents an Objective-C autorelease pool per inference-loop iteration, wrapped in a portable C++ source-level helper. The public header avoids exposing Objective-C++ requirements to consumers.

Do not move Objective-C autorelease management into a host callback or public header. Do not claim Metal/MLX compatibility without an Apple Silicon runtime build and execution.

## 7. Required verification before changing this boundary

- C++ public-header compile test using the supported compiler/toolchain.
- Runtime load/unload and model artifact tests on the supported Apple Silicon host.
- Thread-safety stress test for lifecycle/controller/inference separation.
- Audio callback allocation/lock audit.
- Ring-buffer unit tests for wraparound, full/empty, partial availability, underrun zero-fill, and reset/drain preconditions.
- Frame cadence and 1,920-sample stereo output checks.
- State save/load/prefill round-trip tests.
- MRT2 and MRT3 model parity suites remain separate from these runtime-boundary checks.

No such runtime tests have been run for this workspace. The boundary is frozen from source inspection only.

## 8. Source references

- [Pinned MLXEngine public header](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/include/magentart/mlx_engine.h)
- [Pinned RealtimeRunner public header](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/include/magentart/realtime_runner.h)
- [Pinned ring-buffer public header](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/core/include/magentart/ring_buffer.h)

All upstream source-derived implementation files must retain their original license notices and attribution.
