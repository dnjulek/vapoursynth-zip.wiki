Separable 2D Gaussian blur on the **Vulkan GPU** (`vnode:gpu`). Requires VapourSynth R82 (API 4.3).

## Usage
```python
vszip.GaussBlur(vnode:gpu clip[, float[] sigma=0.5])
```

```python
blur = clip.std.GPUUpload().vszip.GaussBlur(sigma=[1.5, 0.75]).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB GPU clip: 8/16-bit integer, 16-bit half float, or 32-bit float. If a CPU clip is passed, VapourSynth automatically inserts `std.GPUUpload()`.

- sigma (float[], default: 0.5, range: >= 0):\
    Gaussian standard deviation per plane (up to 3 elements). If omitted for chroma planes, it defaults to `sigma[0]` scaled by chroma subsampling. Setting a plane's `sigma` to `0` skips that plane (aliased zero-copy); at least one plane must have `sigma > 0`, and the resulting kernel radius must be smaller than the plane's width and height.
