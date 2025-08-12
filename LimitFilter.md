Performs a soft-limiting between two clips to limit the difference of filtering while avoiding artifacts.

### Usage
```python
vszip.LimitFilter(vnode flt, vnode src[, vnode ref, float[] dark_thr=1, float[] bright_thr=1, float[] elast=2, int[] planes=[]])
```
### Parameters:

- flt\
    Filtered clip (all [VSPresetVideoFormat](https://github.com/vapoursynth/vapoursynth/blob/9d916d58f0f78f4405fba8776fa2b35c94520c3f/include/VapourSynth4.h#L98-L156)).
- src\
    Source clip.
- ref\
    Reference clip, to compute the weight to be applied on filtering diff.
- dark_thr\
    Threshold (8-bit scale) to limit dark filtering diff.
- bright_thr\
    Threshold (8-bit scale) to limit bright filtering diff.
- elast\
    Elasticity of the soft threshold.
- planes\
    Planes to process. Defaults to all.