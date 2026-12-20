Image metric [SSIMULACRA2](https://github.com/cloudinary/ssimulacra2), following libjxl's reference algorithm and supporting both **CPU** and **Vulkan GPU**. Higher is better: 90+ is essentially indistinguishable, ~70 is medium quality, and negative values indicate heavy distortion.

Pass CPU clips to run on the CPU or GPU clips (`std.GPUUpload()`) to run on Vulkan; mixing CPU and GPU `reference`/`distorted` is rejected.

## Usage
```python
vszip.SSIMULACRA2(vnode:all reference, vnode:all distorted)
```

```python
res = core.vszip.SSIMULACRA2(ref, dist)

# Vulkan GPU
res_gpu = core.vszip.SSIMULACRA2(ref.std.GPUUpload(), dist.std.GPUUpload())
```

Each output frame passes `reference` through zero-copy with the float64 frame property `SSIMULACRA2` attached.

### Parameters

- reference, distorted:\
    Constant-format clips of the same dimensions and length.
    - RGB and standard YUV (`4:4:4`, `4:2:2`, `4:4:0`, `4:2:0`) in 8–16-bit integer, 16-bit half float (GPU), or 32-bit float are converted directly inside the filter (reading per-frame `_Matrix`, `_Range`/`_ColorRange`, `_ChromaLocation`, and `_Transfer=8` for linear RGB).
    - Gray and other subsamplings are converted internally to `RGBS` via `resize.Bicubic`.
