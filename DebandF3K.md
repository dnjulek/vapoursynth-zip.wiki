A faster version of [neo_f3kdb](https://github.com/HomeOfAviSynthPlusEvolution/neo_f3kdb) with float support (formerly `vszip.Deband`). For libplacebo radial debanding with both CPU and Vulkan GPU backends, see [DebandPlacebo](DebandPlacebo).

## Usage
```python
vszip.DebandF3K(
    clip: vs.VideoNode,
    range: int = 15,
    thr: Sequence[float] = (0.99, 0.99, 0.99),
    grain: Sequence[float] = (0, 0),
    sample_mode: int = 2,
    seed: int = 0,
    blur_first: bool = True,
    dynamic_grain: bool = False,
    keep_tv_range: bool = False,
    random_algo_ref: int = 1,
    random_algo_grain: int = 1,
    random_param_ref: float = 1.0,
    random_param_grain: float = 1.0,
    thr1: Sequence[float] = thr,
    thr2: Sequence[float] = thr,
    angle_boost: float = 1.5,
    max_angle: float = 0.15,
)
```

### Notes

- Supported formats: integer 8..16-bit and float 32-bit.
- `thr`, `thr1`, `thr2`, and `grain` are specified in a 8-bit float scale [0..255].
- `thr` arrays can be given as 1, 2, or 3 values. Missing elements repeat the last provided value.
- For `grain`, the second value is used for both chroma planes.
- Float output is always clamped to full range (luma/RGB `[0.0, 1.0]`, chroma `[-0.5, 0.5]`).

### How to convert args from neo_f3kdb to vszip
```python
thr = 64
grain = 10

peak14 = float((1 << 14) - 1)
peak16 = float((1 << 16) - 1)
thr255 = thr * 255 / peak14 # use peak16 here if scale=True in neo_f3kdb
grain255 = grain * 255 / peak14 # scale=True does not affect grain

cpp = src.neo_f3kdb.Deband(y=thr, cb=thr, cr=thr, grainy=grain, grainc=grain) 
zig = src.vszip.DebandF3K(thr=thr255, grain=grain255)
```

### Threshold Behavior
Since sources are typically converted from 8-bit, `thr` takes effect in steps of roughly 0.25 for `sample_mode=2` or 0.50 for `sample_mode=1` or `3` (1.0 / sample_points).\
This applies to limited range 16-bit. For float, the first change occurs around 0.30 for `sample_mode=2`.\
Keep in mind that the same `thr` value may yield different results between integer and float formats.

### Parameters

- clip:\
    Input clip.

- range (int, default: 15, range: 0..255):\
    Banding detection range in pixels. Larger values sample references farther away.

- thr (float[], default: (0.99, 0.99, 0.99), range per element: 0..255):\
    Banding detection threshold for respective plane. If difference between current pixel and reference pixel is less than threshold, it will be considered as banded.\
    Set a plane's threshold to `0` to disable debanding for that plane.

- grain (float[], default: (0, 0), range per element: 0..255):\
    Grain strength (luma, chroma). Grain is added after debanding.
    Set to `0` to disable grain.

- sample_mode (int, default: 2):\
    Reference sampling pattern.
    Currently supported modes:
    - `1`: column references (vertical pair)
    - `2`: square references (four points)
    - `3`: row references (horizontal pair)
    - `4`: average of modes 1 and 3
    - `5`: detail-preserving mode using additional thresholds (`thr1`, `thr2`)
    - `6`: Similar to sample mode 4 but uses multiple thresholds for detail preservation.
    - `7`: An extension of `sample_mode=6` that adds a gradient angle check for more intelligent detail preservation.

- seed (int, default: 0):\
    Seed offset used for random reference positions and grain.

- blur_first (bool, default: True):
    - `True`: compare against the averaged reference value.
    - `False`: compare against each reference; a pixel is considered banded only if all reference differences are below the threshold.

- dynamic_grain (bool, default: False):\
    If enabled and grain is non-zero, uses a different grain offset for each frame.

- keep_tv_range (bool, default: False):\
    Integer formats only. If enabled, clamps processed YUV values to TV range.\
    Has **no effect on float formats** (which are always full-range) and no effect on RGB.

- random_algo_ref (int, default: 1):\
    Random number algorithm for picking reference offsets.
    - `0`: old
    - `1`: uniform
    - `2`: gaussian

- random_algo_grain (int, default: 1):\
    Random number algorithm for generating grain.
    - `0`: old
    - `1`: uniform
    - `2`: gaussian

- random_param_ref (float, default: 1.0, range: 0..255):\
    Parameter for the reference RNG (currently only meaningful for the gaussian algorithm).

- random_param_grain (float, default: 1.0, range: 0..255):\
    Parameter for the grain RNG (currently only meaningful for the gaussian algorithm).

- thr1 (float[], default: thr, range per element: 0..255):\
    Additional detail protection threshold for `sample_mode=5/6/7` (max difference check). Higher values preserve more detail.

- thr2 (float[], default: thr, range per element: 0..255):\
    Additional gradient/texture protection threshold for `sample_mode=5/6/7` (midpoint difference checks). Higher values preserve more texture.

- angle_boost (float, default: 1.5):\
    A multiplier used in `sample_mode=7` to increase the debanding strength on consistent gradients.

- max_angle (float, default: 0.15, range: 0..1):\
    The threshold for the gradient angle check in `sample_mode=7`.