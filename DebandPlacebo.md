Multi-iteration radial debanding, grain, and dithering filter ported from [libplacebo](https://code.videolan.org/videolan/libplacebo), supporting both **CPU** and **Vulkan GPU**. Pass a CPU clip to run on the CPU or a GPU clip (`std.GPUUpload()`) to run on Vulkan.

For the neo_f3kdb debander, see [DebandF3K](DebandF3K).

## Usage
```python
vszip.DebandPlacebo(
    vnode:all clip[,
    int[] iterations=1,
    float[] threshold=3.0,
    float[] radius=16.0,
    float[] grain=4.0,
    int[] planes=[],
    bint dither=True,
    int dither_algo=0]
)
```

```python
out = clip.vszip.DebandPlacebo(iterations=2, threshold=4.0, radius=16.0, grain=4.0)

# Vulkan GPU
out_gpu = clip.std.GPUUpload().vszip.DebandPlacebo(iterations=2, threshold=4.0, radius=16.0, grain=4.0).std.GPUDownload()
```

### Parameters

- clip:\
    Constant-format Gray, YUV or RGB clip. CPU accepts 8–16-bit integer, 16-bit half float, or 32-bit float; the Vulkan GPU backend accepts 8/16-bit integer, 16-bit half float, or 32-bit float.

- iterations (int[], default: 1, range: 0..16):\
    Number of radial debanding iterations per plane (up to 3 elements; missing elements repeat the last value). `0` skips debanding while still applying grain/dithering if enabled.

- threshold (float[], default: 3.0, range: 0..1e6):\
    Debanding threshold per plane (in libplacebo's scale). Higher values smooth stronger gradients at the cost of fine detail.

- radius (float[], default: 16.0, range: 0..1e6):\
    Initial radial sampling range in pixels per plane; grows with each iteration.

- grain (float[], default: 4.0, range: 0..1e6):\
    Post-deband grain strength per plane. `0` disables grain.

- planes (int[], default: all planes):\
    Plane indices to process. Unprocessed planes are aliased zero-copy; `planes=[]` passes the input clip through unchanged.

- dither (bint, default: True):\
    Apply ordered/noise dithering when outputting 8-bit integer clips (on the first processed plane, matching libplacebo's 8-bit path).

- dither_algo (int, default: 0, range: 0..3):\
    Dithering algorithm used when `dither=True` on 8-bit output:
    - `0`: blue noise
    - `1`: Bayer
    - `2`: ordered fixed
    - `3`: white noise
