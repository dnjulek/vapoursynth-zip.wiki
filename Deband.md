A faster version of [neo_f3kdb](https://github.com/HomeOfAviSynthPlusEvolution/neo_f3kdb) with float support.

## Usage
```python
vszip.Deband(
    clip: vs.VideoNode,
    range: int = 15,
    thr: Sequence[float] = (64, 64, 64),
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
- Integer clips below 16-bit are internally promoted to 16-bit, processed, then converted back to the original depth using error-diffusion dithering.
- `thr`, `thr1`, `thr2`, and `grain` are specified in a 14-bit float scale [0..16383] (matching the original f3kdb-style parameter scale).
- `thr` arrays can be given as 1, 2, or 3 values. Missing elements repeat the last provided value.
- For `grain`, the second value is used for both chroma planes.
- TODO: sample_mode 6 and 7

### Parameters

- clip:\
    Input clip.

- range (int, default: 15, range: 0..16383):\
    Banding detection range in pixels. Larger values sample references farther away.

- thr (float[], default: (64, 64, 64), range per element: 0..16383):\
    Banding detection threshold for respective plane. If difference between current pixel and reference pixel is less than threshold, it will be considered as banded.\
    Set a plane's threshold to `0` to disable debanding for that plane.

- grain (float[], default: (0, 0), range per element: 0..16383):\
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

- seed (int, default: 0):\
    Seed offset used for random reference positions and grain.

- blur_first (bool, default: True):
    - `True`: compare against the averaged reference value.
    - `False`: compare against each reference; a pixel is considered banded only if all reference differences are below the threshold.

- dynamic_grain (bool, default: False):\
    If enabled and grain is non-zero, uses a different grain offset for each frame.

- keep_tv_range (bool, default: False):\
    If enabled, clamps processed values to TV range.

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

- thr1 (float[], default: thr, range per element: 0..16383):\
    Additional detail protection threshold for `sample_mode=5` (max difference check). Higher values preserve more detail.

- thr2 (float[], default: thr, range per element: 0..16383):\
    Additional gradient/texture protection threshold for `sample_mode=5` (midpoint difference checks). Higher values preserve more texture.

- angle_boost (float, default: 1.5):\
    Currently has no effect.

- max_angle (float, default: 0.15, range: 0..1):\
    Currently has no effect.