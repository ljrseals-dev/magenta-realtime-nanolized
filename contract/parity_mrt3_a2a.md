# MRT3 Audio-to-Audio Behavioral Parity Contract

**Contract revision:** 1.0, source-derived  
**Upstream:** `magenta/magenta-realtime@adac8156e32696298a608349cbe8e8232fcef6c1`  
**Primary oracle implementation:** `tests/test_bitlevel_parity_a2a.py`  
**Oracle file SHA-1 (Git blob):** `c7c850db6e58b6c2cffb53b818e9394660500c57`  
**Reference generator:** `scripts/generate_test_reference_a2a.py`  
**Reference generator Git blob:** `b8d3b01f915f1cb165feb8cff06dd3f5883db34a`

This contract applies only to MRT3 audio-to-audio (A2A). It is intentionally separate from MRT2. The A2A parity test explicitly notes that it is not enabled in GitHub Actions because it requires a large checkpoint and generated reference data. That limitation must remain visible; a skipped or unavailable test is not a pass.

## 1. Model and data path

MRT3 A2A consumes a live or pre-encoded audio conditioning stream and generates synchronized accompaniment. The documented public path uses 48 kHz stereo audio, SpectroStream encoding, MusicCoCa style conditioning, role conditioning, CFG scales, and a streaming encoder-decoder model.

The documented frame cadence is 25 Hz: one 40 ms output frame per 40 ms input frame. The waveform-input path has one frame of output delay due to the SpectroStream encoder. Preserve this delay and do not silently align or trim it away.

## 2. Reference parity configuration

The pinned test defaults to model registry name `mrt3_base`, overridable through `MRT_PARITY_MODEL`. It runs fp32 and constructs the model from its registered configuration and checkpoint.

Reference conditioning is defined in the pinned test and generator:

- Fixed reference frame: `[667, 704, 810, 537, 429, 709, 6, 6, 6, 6, 6, 6, 688, 893, 411, 464, 998, 126, 1030, 42, 6, CFG_musiccoca, CFG_audio, CFG_role]`
- CFG reference scales: musiccoca `2.0`, audio `0.1`, role `2.0`
- CFG token bins are computed from the selected model's own CFG token configuration. They must not be hard-coded across model variants.
- Sampling constants: temperature `1.3`, top-k `40`
- Inference mode: `training=False`

The test uses three streaming steps: step 1 forces known output tokens; subsequent steps exercise sampled output, previous-frame state, and distance-aware dropout. JAX depth samples are teacher-forced as the previous frame between steps to make comparisons deterministic.

## 3. Required comparison surfaces

The pinned test compares the following independently:

1. Step 1 forced output tokens exactly match the supplied forced-token fixture.
2. Temporal inputs and temporal outputs match JAX fp32 references across the captured steps.
3. Depth decoder logits match JAX references at every RVQ index for non-forced steps.
4. Windowed depth-logit rows match the corresponding slices of the full JAX logits, using each RVQ level's configured reserved-token offset and codebook-size window.

The step-1 depth logits are not treated as meaningful parity targets because the output is overridden by forced tokens. Do not reinterpret forced-output correctness as a logit-parity pass.

The source test uses three steps: forced-token step 1, then normal steps 2 and 3. It teacher-forces the JAX reference depth samples into the previous-frame state between steps.

## 4. Numerical acceptance

The active test constant is `_ATOL = 1e-3`, with `rtol=0`, for fp32 intermediate comparisons. Exact forced-token output checks use integer equality. The source comment reports tighter observed errors below approximately `1e-4`, but this is not the active assertion threshold.

The test also contains internal consistency checks between windowed and full logits. Those checks must be retained independently from the cross-backend JAX-versus-MLX comparison.

No parity result is asserted by this document. The upstream test itself is marked as requiring a large checkpoint and reference data and is currently skipped in CI.

## 5. Streaming behavior contract

The public A2A guide states:

- Input may be a 48 kHz stereo waveform or pre-encoded tokens of shape `(num_frames, num_rvq)`.
- Chunks may have arbitrary lengths; leftover samples carry over to the next call.
- The caller passes the returned `A2AStreamState` into the next call to continue.
- Prompt, role, and CFG scales may change between calls.
- Feeding a track in chunks is documented to produce the same output as processing the whole track.
- Waveform input has one 40 ms frame of output latency due to SpectroStream encoder delay.
- `forced_silence_sec` defaults to `0.0`.
- `style_rvq_levels` defaults to `6`; `None` retains all 12 style RVQ levels.
- With `frames=N` and no input audio, the audio input is masked.

The whole-track/chunked-stream equivalence claim is a required behavioral gate, but the documentation statement alone is not a golden test. It must be exercised with deterministic input, fixed seed/state, identical prompt/role/CFG schedules, and multiple chunk partitions, including boundaries that leave partial audio samples pending.

## 6. Model-level dimensions and controls

The pinned MRT3 model card describes:

- Input audio: 8 RVQ levels of SpectroStream tokens.
- Style: 12 MusicCoCa tokens.
- Output: 12 RVQ SpectroStream tokens per generated frame.
- Codec cadence: 25 Hz (40 ms per frame).
- Stereo output: 48 kHz after decoding.
- CFG ranges: style/musiccoca `[-1, 4]` in steps of `0.2`; input audio `[0, 2]` in steps of `0.1`; role `[-1, 4]` in steps of `0.2`.

Treat the model card as the source for the above model-level description and the test code as the source for the exact parity reference setup. Do not collapse MRT3's encoder-decoder streaming state into MRT2's frame-wise decoder state.

## 7. Required fixtures and metadata

The A2A fixture set must include:

- `jax_fp32_forced_tokens.npy`
- `jax_fp32_stepN_temporal_inputs.npy`
- `jax_fp32_stepN_temporal_outputs.npy`
- `jax_fp32_stepN_depth_samples.npy`
- `jax_fp32_stepN_depth_logits.npy`

Store model name, checkpoint SHA-256, generator source SHA, upstream commit, JAX/MLX versions, platform, dtype, shape, and SHA-256 for every fixture. The selected model must match the fixture directory and checkpoint exactly.

A2A fixture generation and execution are currently **NOT RUN** in this workspace. See [../fixtures/README.md](../fixtures/README.md).

## 8. Change control

Any changes to the reference frame, CFG discretization, token offsets, forced-output path, RVQ windows, stream-state handling, chunk carry-over, latency, role schedule, style truncation, or tolerances require a new contract revision and fresh fixtures generated from the unmodified pinned upstream.

## 9. Source references

- [Pinned MRT3 A2A parity test](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/tests/test_bitlevel_parity_a2a.py)
- [Pinned A2A reference generator](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/scripts/generate_test_reference_a2a.py)
- [Pinned A2A behavior guide](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/docs/audio_to_audio.md)
- [Pinned MRT3 model card](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/MODEL-MRT3.md)

Google source files retain their original Apache-2.0 notices. This contract summarizes observable behavior and does not replace upstream license notices.
