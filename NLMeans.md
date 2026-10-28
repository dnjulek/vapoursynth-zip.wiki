Spatio-temporal non-local means denoiser on the CPU, ported from the CUDA NLMeans in [vszipcu](https://github.com/dnjulek/vapoursynth-zipcu). Its interface, defaults and algorithm are those of [KNLMeansCL](https://github.com/Khanattila/KNLMeansCL). The output agrees closely with the GPU versions but isn't guaranteed bit-identical (see [Differences](#differences-from-knlmeanscl--vszipcu)).

## Usage
Signature (argument order and defaults):
```
vszip.NLMeans(vnode clip[, int d=1, int a=2, int s=4, float h=1.2, string channels="auto", int wmode=0, float wref=1.0, vnode rclip=None])
```

It can replace `core.knlm.KNLMeansCL` with the same keyword arguments, minus the OpenCL device ones (`device_type`, `device_id`, `ocl_x`, `ocl_y`, `ocl_r`, `info`):

```python
# KNLMeansCL
den = clip.knlm.KNLMeansCL(d=1, a=2, s=4, h=1.2)
# vszip
den = clip.vszip.NLMeans(d=1, a=2, s=4, h=1.2)

# chroma of a 4:2:0 clip, then luma
den = clip.vszip.NLMeans(h=1.0, channels="UV").vszip.NLMeans(h=1.2, channels="Y")
```

### Parameters

- clip:\
    Input clip: constant-format Gray, YUV or RGB, in 8–16-bit integer, 16-bit float or 32-bit float.

- d (int, default: 1, range: 0..16):\
    Temporal radius. Frame `n` uses radius `min(d, n)`, so frame 0 is spatial-only; past the end of the clip the last frame is repeated. `0` disables temporal filtering.

- a (int, default: 2, range: 1..64):\
    Search radius, in pixels of the processed plane. The `(2a+1) x (2a+1)` window must fit the plane. Work grows with `(2a+1)^2 * (2d+1)`.

- s (int, default: 4, range: 0..8):\
    Similarity radius: patches of `(2s+1) x (2s+1)` pixels are compared.

- h (float, default: 1.2):\
    Filtering strength. Higher denoises more and keeps less detail. It uses the 8-bit scale at every bit depth, so don't rescale it for 16-bit or float clips.

- channels (string, default: `"auto"`):\
    Planes to filter, sharing one patch distance:\
    `"Y"`: luma only (default for Gray and YUV).\
    `"UV"`: both chroma planes.\
    `"YUV"`: all planes, 4:4:4 only.\
    `"RGB"`: all planes (default for RGB).

- wmode (int, default: 0, range: 0..3):\
    Weighting function of the patch distance `x`:\
    0 = `exp(-x)` (Welsch)\
    1 = `max(1 - x, 0)`\
    2 = `max(1 - x, 0)^2`\
    3 = `max(1 - x, 0)^8`

- wref (float, default: 1.0, range: >= 0):\
    Weight of the center pixel, relative to the best candidate. Smaller values filter more.

- rclip (clip):\
    Clip used to compute the weights (e.g. a pre-filtered copy); the averaged values still come from `clip`. Must match `clip`'s format, size and length.

## Differences from KNLMeansCL / vszipcu

- No OpenCL/CUDA device arguments; also accepts 9–15-bit input.
- `wmode` 1–3 matched vszipcu bit for bit in testing; `wmode` 0 uses a fast `exp` (about 1e-6 error).
- Negative RGB distances (samples outside [0, 1]) are clamped to zero, avoiding an overflow the GPU versions can hit.
- If the total weight is zero, the source pixel is kept instead of NaN.
- With `wmode=0` and `wref=0`, extremely small weights (below ~1e-38) are dropped, so a few pixels may keep the source value where the GPU averages.
