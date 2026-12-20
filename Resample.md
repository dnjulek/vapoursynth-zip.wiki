2D separable and polar (EWA) image resampler on the **Vulkan GPU** (`vnode:gpu`), with optional linearization and sigmoidization following libplacebo's resampling pipeline. Requires VapourSynth R82 (API 4.3).

## Usage
```python
vszip.Resample(
    vnode:gpu clip,
    int width,
    int height[,
    string filter="ewa_lanczos",
    float clamp=None,
    float blur=None,
    float taper=None,
    float radius=None,
    float param1=None,
    float param2=None,
    float src_width=None,
    float src_height=None,
    float sx=0.0,
    float sy=0.0,
    float antiring=0.0,
    bint sigmoidize=None,
    float sigmoid_center=0.75,
    float sigmoid_slope=6.5,
    bint linearize=None,
    int trc=1,
    float min_luma=1e-6]
)
```

```python
up = clip.std.GPUUpload().vszip.Resample(
    width=1920,
    height=1080,
    filter="ewa_lanczossharp",
).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB GPU clip: 8/16-bit integer, 16-bit half float, or 32-bit float. If a CPU clip is passed, VapourSynth automatically inserts `std.GPUUpload()`.

- width, height (int, required, range: > 0):\
    Output dimensions. Must be divisible by the clip's chroma subsampling.

- filter (string, default: `"ewa_lanczos"`):\
    Resampling filter preset. Supported scaling presets:
    - Separable: `"bilinear"`, `"triangle"`, `"spline16"`, `"spline36"`, `"spline64"`, `"lanczos"`, `"bicubic"`, `"hermite"`, `"gaussian"`, `"mitchell"`, `"mitchell_clamp"`, `"sinc"`, `"ginseng"`, `"catmull_rom"`, `"robidoux"`, `"robidouxsharp"`
    - Polar (EWA): `"ewa_lanczos"`, `"ewa_lanczossharp"`, `"ewa_lanczos4sharpest"`, `"ewa_jinc"`, `"ewa_ginseng"`, `"ewa_hann"`, `"ewa_hanning"`, `"ewa_robidoux"`, `"ewa_robidouxsharp"`

- clamp (float, default: preset, range: 0..1):\
    Clamping factor for negative lobes (`0` disables clamping, `1` clamps all negative weights).

- blur (float, default: preset, range: 0..100):\
    Kernel blur multiplier (`0` resets to neutral `1.0`).

- taper (float, default: preset, range: 0..1):\
    Kernel taper factor.

- radius (float, default: preset, range: (0, 16]):\
    Overrides the kernel radius for resizable kernels (`sinc`, `jinc`, `lanczos`, `ewa_*`, etc.).

- param1, param2 (float, default: preset):\
    Tunable kernel parameters (e.g., cubic `b` and `c` for `"bicubic"`, sigma for `"gaussian"`).

- src_width, src_height (float, default: clip width / height, range: > 0):\
    Source crop window dimensions in input pixel coordinates.

- sx, sy (float, default: 0.0):\
    Source crop window top-left offset in input pixel coordinates.

- antiring (float, default: 0.0 or preset, range: 0..1):\
    Anti-ringing strength. Presets with built-in anti-ringing (such as `"ewa_lanczos4sharpest"`) keep their preset value.

- linearize (bint, default: `True` for RGB, `False` otherwise):\
    Linearize light before resampling and re-encode afterward (RGB and Gray only; ignored for YUV).

- sigmoidize (bint, default: `True` for RGB, `False` otherwise):\
    Apply sigmoidal compression during resampling to reduce ringing (RGB and Gray only; ignored for YUV).

- sigmoid_center (float, default: 0.75, range: (0, 1)):\
    Center point of the sigmoid curve.

- sigmoid_slope (float, default: 6.5, range: (0, 20]):\
    Steepness of the sigmoid curve.

- trc (int, default: 1, range: 0..17):\
    Transfer characteristic used when `linearize=True` (matches `pl_color_transfer`):
    `0`=unknown (gamma 2.2), `1`=BT.1886, `2`=sRGB, `3`=linear, `4`=gamma 1.8, `5`=gamma 2.0, `6`=gamma 2.2, `7`=gamma 2.4, `8`=gamma 2.6, `9`=gamma 2.8, `10`=ProPhoto, `11`=ST.428, `12`=PQ, `13`=HLG, `14`=V-Log, `15`=S-Log1, `16`=S-Log2, `17`=scRGB.

- min_luma (float, default: 1e-6, range: >= 0):\
    Minimum black luminance (in nits) used by transfer functions such as BT.1886 and HLG.
