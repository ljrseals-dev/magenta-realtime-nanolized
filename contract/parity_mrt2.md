# MRT2 Behavioral Parity Contract

**Contract revision:** 1.0, source-derived  
**Upstream:** `magenta/magenta-realtime@adac8156e32696298a608349cbe8e8232fcef6c1`  
**Primary oracle implementation:** `tests/test_bitlevel_parity.py`  
**Oracle file SHA-1 (Git blob):** `9cb0ee428a676653b161e7ed76312f15ca8b4a90`  
**Reference generator:** `scripts/generate_test_reference.py`  
**Reference generator Git blob:** `c9ef44f62899bd4a8247a16a9ed93621b54e3fbf`

This document freezes the behavior that a future MRT2 rewrite must preserve. It is a specification derived from the pinned source and test code, not a claim that fixtures have been captured or tests have passed in this workspace.

## 1. Model and path separation

This contract applies to MRT2 only. The reference test defaults to `mrt2_small` and permits `mrt2_base` through the reference generator's model option. MRT3 audio-to-audio behavior is governed by [parity_mrt3_a2a.md](parity_mrt3_a2a.md) and must not be folded into this contract.

The reference path constructs a `MagentaRTSampler` from the model's depthformer and SpectroStream configuration, loads the selected checkpoint, and compares MLX fp32 intermediates against JAX fp32 references.

## 2. Conditioning input

The reference test uses these conditioning values before adding the reserved-token offset:

- MusicCoCa tokens: `[660, 1016, 295, 206, 857, 841, 391, 857, 619, 70, 401, 22]`
- MIDI notes: 127 zero values followed by one value `1`
- Drums: `[-1]`
- CFG conditioning: `[4, 4, 4]`
- Reserved-token offset: `7` (six system reserved tokens plus one dropout token)

The resulting conditioning sequence is one batch, one time position, int32 channels, with a valid sequence mask. The exact channel count is the sum of the four listed groups; do not reorder, normalize, truncate, or reinterpret these groups.

The deterministic test constants are temperature `1.3` and top-k `40`. The test uses inference mode (`training=False`).

## 3. Required comparison surfaces

The pinned parity test captures and compares:

1. `temporal_inputs`
2. `temporal_outputs`
3. `depth_logits` for every RVQ iteration, with JAX-sampled tokens teacher-forced into the MLX depth decoder

The test runs two streaming steps. Before the second step, it injects the JAX reference depth samples as the previous frame so the temporal inputs are deterministic and the state progression is comparable. A rewrite must preserve this teacher-forcing procedure when reproducing the oracle.

The reference generator saves JAX fp32 reference arrays in `tests/testdata/`. The test expects the model checkpoint and reference data to exist; it skips if they do not.

## 4. Numerical acceptance

The test constant is `_ATOL = 1e-3` and comparisons use `numpy.testing.assert_allclose(..., atol=_ATOL, rtol=0)`. Therefore the executable test's current acceptance condition is absolute error no greater than the stated tolerance with zero relative tolerance.

The source comment describes a tighter target of less than `1e-4` and cites measured errors around `3e-5` for temporal values and around `6.3e-5` for depth logits. This is reported historical measurement context, not the active assertion threshold. A future stricter gate may be adopted only after fixture regeneration and explicit review; do not silently substitute the comment for the executable assertion.

No fp16/bf16 tolerance is defined by this parity test. The reference path explicitly sets compute dtype to fp32 and avoids bf16 conversion when loading weights.

## 5. State and sampling semantics

- Preserve autoregressive frame progression and the decoder's previous-frame state.
- Preserve the JAX teacher-forced token sequence between streaming steps.
- Compare raw depth logits before any downstream soft-cap transformation as captured by the test.
- Compare every RVQ depth position; do not compare only a selected codebook or aggregate statistic.
- Keep sampling randomness out of the logit comparison by teacher-forcing the JAX-sampled depth tokens.

The test's captured tensor shapes are oracle-derived. Store actual shape, dtype, byte order, and array hash in the fixture manifest when references are captured; do not invent fixed dimensions where the model configuration determines them.

## 6. Required fixtures and metadata

The MRT2 fixture set must include, for each captured step:

- `jax_fp32_stepN_temporal_inputs.npy`
- `jax_fp32_stepN_temporal_outputs.npy`
- `jax_fp32_stepN_depth_samples.npy`
- `jax_fp32_stepN_depth_logits.npy`

At minimum, the test requires step 1 temporal inputs and the model checkpoint; full acceptance requires all expected references for both steps. Include the exact model variant, checkpoint SHA-256, generator source SHA, upstream commit, JAX/MLX versions, platform, dtype, shapes, and SHA-256 of each fixture.

Fixture creation is currently **NOT RUN** in this workspace. See [../fixtures/README.md](../fixtures/README.md).

## 7. Change control

Any proposed change to token ordering, offsets, masks, model variant, sequence state, teacher forcing, sampling constants, tensor dtype, or tolerance is a contract change. It requires a new revision, a written rationale, regenerated reference fixtures from the unmodified pinned upstream, and review before the rewrite proceeds.

## 8. Source references

- [Pinned MRT2 parity test](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/tests/test_bitlevel_parity.py)
- [Pinned JAX reference generator](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/scripts/generate_test_reference.py)
- [Pinned MRT2 model card](https://github.com/magenta/magenta-realtime/blob/adac8156e32696298a608349cbe8e8232fcef6c1/MODEL-MRT2.md)

Google source files retain their original Apache-2.0 notices. This contract summarizes observable behavior and does not replace upstream license notices.
