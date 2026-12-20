2D/3D frequency-domain denoiser supporting both **CPU** and **Vulkan GPU**, compatible with [dfttest](https://github.com/HomeOfVapourSynthEvolution/VapourSynth-DFTTest) / [vs-dfttest2](https://github.com/AmusementClub/vs-dfttest2) (fixed `sbsize=16`, temporal `tbsize` 1–7). Pass a CPU clip to run on the CPU or a GPU clip (`std.GPUUpload()`) to run on Vulkan.

## Usage
```python
vszip.DFTTest(
    vnode:all clip[,
    int ftype=0,
    float sigma=8.0,
    float sigma2=8.0,
    float pmin=0.0,
    float pmax=500.0,
    int sbsize=16,
    int sosize=12,
    int tbsize=3,
    int swin=0,
    int twin=7,
    float sbeta=2.5,
    float tbeta=2.5,
    bint zmean=True,
    float f0beta=1.0,
    float[] slocation=None,
    float[] ssx=None,
    float[] ssy=None,
    float[] sst=None,
    int ssystem=0,
    int[] planes=[]]
)
```

```python
den = clip.vszip.DFTTest(sigma=8.0, tbsize=3)

# Spatial-only with a frequency-dependent sigma curve on Vulkan GPU
den_gpu = clip.std.GPUUpload().vszip.DFTTest(
    tbsize=1,
    slocation=[0.0, 4.0, 0.5, 8.0, 1.0, 16.0],
).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB clip. CPU accepts 8–16-bit integer, 16-bit half float, or 32-bit float; the Vulkan GPU backend accepts 8–16-bit integer or 32-bit float.

- ftype (int, default: 0, range: 0..4):\
    Frequency-domain filter type:
    - `0`: generalized Wiener filter (`sigma`, `f0beta`)
    - `1`: hard threshold (`sigma`)
    - `2`: constant multiplier (`sigma`)
    - `3`: dual multiplier (`sigma` when `pmin <= psd <= pmax`, else `sigma2`)
    - `4`: smooth ramp multiplier (`sigma`, `sigma2`, `pmin`, `pmax`)

- sigma (float, default: 8.0):\
    Primary denoising strength (or multiplier for `ftype=2/3/4`), in 8-bit scale across all bit depths.

- sigma2 (float, default: 8.0):\
    Secondary strength/multiplier used by `ftype=3` and `ftype=4`.

- pmin, pmax (float, default: 0.0 / 500.0, range: >= 0):\
    Power spectral density bounds used by `ftype=3` and `ftype=4`.

- sbsize (int, default: 16):\
    Spatial block size. Currently fixed at `16`.

- sosize (int, default: 12, range: 0..15):\
    Spatial block overlap in pixels. When `sosize > 8` (>50% overlap), `sbsize - sosize` must divide `sbsize` (e.g., `12` or `14`).

- tbsize (int, default: 3, range: odd 1..7):\
    Temporal window length (`1`, `3`, `5`, or `7`, i.e., temporal radius 0–3). `1` is spatial-only.

- swin, twin (int, default: 0 / 7, range: 0..11):\
    Spatial and temporal analysis/synthesis window functions (`0`=Hanning, `1`=Hamming, `2`=Blackman, `3`=4-term Blackman-Harris, `4`=Kaiser-Bessel, `5`=7-term Blackman-Harris, `6`=flat top, `7`=rectangular, `8`=Bartlett, `9`=Bartlett-Hann, `10`=Nuttall, `11`=Blackman-Nuttall).

- sbeta, tbeta (float, default: 2.5):\
    Shape parameter for Kaiser-Bessel windows (`swin=4` / `twin=4`).

- zmean (bint, default: True):\
    Subtract the window-weighted mean before filtering and add it back afterward. Requires a window with non-zero DC response.

- f0beta (float, default: 1.0, range: > 0):\
    Power exponent for the generalized Wiener filter (`ftype=0`). `1.0` is the standard Wiener filter; `0.5` is spectral subtraction.

- slocation (float[], default: None):\
    Pairs `[freq0, sigma0, freq1, sigma1, ...]` defining a piecewise-linear radial frequency curve covering `[0.0, 1.0]`. Overrides `sigma` when given.

- ssx, ssy, sst (float[], default: None):\
    Per-axis `[freq, sigma]` piecewise-linear curves (horizontal, vertical, temporal), each covering `[0.0, 1.0]`. Used when `slocation` is not specified.

- ssystem (int, default: 0, range: 0..1):\
    Frequency-domain weighting mode (`0` or `1`).

- planes (int[], default: all planes):\
    Plane indices to process. Unprocessed planes are aliased zero-copy.
