Neural-network edge-directed interpolation (deinterlacer and 2x vertical doubler) supporting both **CPU** and **Vulkan GPU**, compatible with [znedi3](https://github.com/sekrit-twc/znedi3). Pass a CPU clip to run on the CPU or a GPU clip (`std.GPUUpload()`) to run on Vulkan.

## Usage
```python
vszip.NNEDI3(
    vnode:all clip,
    int field[,
    bint dh=False,
    int[] planes=[],
    int nsize=6,
    int nns=1,
    int qual=1,
    int etype=0,
    int pscrn=2,
    bint int16_predictor=True]
)
```

```python
# Deinterlace (same rate, keep top field)
out = clip.vszip.NNEDI3(field=1)

# Double height (anti-aliasing / upscaling base)
up = clip.vszip.NNEDI3(field=1, dh=True, nsize=4, nns=3, qual=2)

# Vulkan GPU
up_gpu = clip.std.GPUUpload().vszip.NNEDI3(field=1, dh=True, nsize=4, nns=3, qual=2).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB clip: 8–16-bit integer, 16-bit half float, or 32-bit float (both CPU and Vulkan GPU). When `dh=False`, every processed plane's height must be even.

- field (int, required, range: 0..3):\
    Field selection and rate mode:
    - `0`: same rate, keep bottom field
    - `1`: same rate, keep top field
    - `2`: double rate (alternates each frame), starts with bottom
    - `3`: double rate (alternates each frame), starts with top

- dh (bint, default: False):\
    Doubles the clip height by copying input lines to every other output row and interpolating the missing lines. `field` must be `0` or `1`, and all planes must be processed when `dh=True`.

- planes (int[], default: all planes):\
    Plane indices to process. Unprocessed planes are aliased zero-copy when `dh=False`.

- nsize (int, default: 6, range: 0..6):\
    Predictor neighbourhood window size:
    - `0`: 8x6, `1`: 16x6, `2`: 32x6, `3`: 48x6, `4`: 8x4, `5`: 16x4, `6`: 32x4.

- nns (int, default: 1, range: 0..4):\
    Number of predictor neurons:
    - `0`: 16, `1`: 32, `2`: 64, `3`: 128, `4`: 256.

- qual (int, default: 1, range: 1..2):\
    Number of predictor networks averaged (`1` = fast, `2` = higher quality).

- etype (int, default: 0, range: 0..1):\
    Weights training error metric: `0` = absolute error (abs), `1` = squared error (mse).

- pscrn (int, default: 2, range: 0..4):\
    Prescreener mode:
    - `0`: none (run full predictor on every pixel)
    - `1`: original prescreener
    - `2`: new prescreener (level 0)
    - `3`: new prescreener (level 1)
    - `4`: new prescreener (level 2)

- int16_predictor (bint, default: True):\
    CPU only: use the fast quantized INT16-HQ SIMD predictor (nets sensitive to 16-bit quantization are automatically gated to exact FP32). Set to `False` to force FP32 everywhere on CPU. Ignored on Vulkan GPU (which always runs FP32).

### Weights File

`nnedi3_weights.bin` is bundled with the wheel and installed alongside the plugin library (SHA-256 verified on load and cached process-wide). Source builds can embed it directly inside the binary with `-Dembed_weights=true`.
