Physically-based film-grain synthesis on the **Vulkan GPU** (`vnode:gpu`), compatible with `vs-fgrain-cuda`. Requires VapourSynth R82 (API 4.3).

## Usage
```python
vszip.FGrain(
    vnode:gpu clip[,
    int num_iterations=800,
    float grain_radius_mean=0.1,
    float grain_radius_std=0.0,
    float sigma=0.8,
    int seed=0,
    int mode=0]
)
```

```python
# Process luma in GRAYS on Vulkan GPU
y = clip.std.ShufflePlanes(0, vs.GRAY).resize.Point(format=vs.GRAYS)
grained = y.std.GPUUpload().vszip.FGrain(
    num_iterations=800,
    grain_radius_mean=0.1,
    grain_radius_std=0.0,
    sigma=0.8,
    seed=0,
).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format 32-bit float Gray (`GRAYS`) GPU clip. If a CPU clip is passed, VapourSynth automatically inserts `std.GPUUpload()`.

- num_iterations (int, default: 800, range: 1..1048576):\
    Number of Monte Carlo sampling iterations per pixel (higher reduces synthesis noise and increases compute cost).

- grain_radius_mean (float, default: 0.1, range: (0, 100]):\
    Mean grain radius in pixel units.

- grain_radius_std (float, default: 0.0, range: >= 0):\
    Standard deviation of the grain radius distribution.

- sigma (float, default: 0.8, range: >= 0):\
    Gaussian point-spread filter standard deviation.

- seed (int, default: 0):\
    Random seed offset.

- mode (int, default: 0, range: 0..1):\
    Execution path: `0` = fast binned path (falls back to exact when geometry exceeds shared memory), `1` = exact Monte Carlo path.
