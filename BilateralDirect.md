Direct 2D spatial-range bilateral filter ported from [VapourSynth-BilateralGPU](https://github.com/WolframRhodium/VapourSynth-BilateralGPU), supporting both **CPU** and **Vulkan GPU**, with an importance-subsampled multi-ring circular disk tap schedule (exact full window for `radius <= 2`, subsampled beyond `2σ`) and an optional joint-bilateral `ref` guide clip. Pass a CPU clip to run on the CPU or a GPU clip (`std.GPUUpload()`) to run on Vulkan; mixing CPU and GPU `clip`/`ref` is rejected.

For the PBFIC / truncated recursive bilateral filter, see [BilateralRecursive](BilateralRecursive).

## Usage
```python
vszip.BilateralDirect(
    vnode:all clip[,
    float[] sigma_spatial=3.0,
    float[] sigma_color=0.02,
    int[] radius=[],
    vnode:all ref=None,
    int[] planes=[],
    bint use_shared_memory=True]
)
```

```python
out = clip.vszip.BilateralDirect(sigma_spatial=[3.0, 1.5], sigma_color=0.02)

# Joint bilateral on Vulkan GPU
out_gpu = clip.std.GPUUpload().vszip.BilateralDirect(ref=guide.std.GPUUpload(), sigma_spatial=3.0, sigma_color=0.02).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB clip. CPU accepts 8–16-bit integer, 16-bit half float, or 32-bit float; the Vulkan GPU backend accepts 8/16-bit integer, 16-bit half float, or 32-bit float.

- sigma_spatial (float[], default: 3.0, range: 0..10000):\
    Spatial Gaussian sigma per plane (up to 3 elements). If omitted for chroma planes, it defaults to `sigma_spatial[0]` scaled by chroma subsampling (`sqrt(1 / (subW * subH))`). Setting a plane's `sigma_spatial` to `0` skips that plane.

- sigma_color (float[], default: 0.02, range: 0..10000):\
    Range (intensity) Gaussian sigma in `[0, 1]` scale per plane (missing elements repeat the last value). Setting a plane's `sigma_color` to `0` skips that plane.

- radius (int[], default: derived from `sigma_spatial`, range: 1..10000):\
    Per-plane circular window radius in pixels. When omitted for a plane, derived automatically from `sigma_spatial`. For very large spatial sigmas (`radius > 128`), use [BilateralRecursive](BilateralRecursive).

- ref (vnode:all, default: None):\
    Optional guide clip used to compute range weights (joint/cross bilateral filter). Must match `clip`'s format and dimensions and have at least as many frames.

- planes (int[], default: all planes):\
    Plane indices to process. Unprocessed planes are aliased zero-copy; `planes=[]` (or all planes having zero sigma) returns the input clip unchanged.

- use_shared_memory (bint, default: True):\
    Vulkan GPU only: allow the tiled shared-memory kernel when the window fits in device shared memory (ignored on CPU).
