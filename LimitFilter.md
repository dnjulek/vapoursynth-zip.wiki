Performs a soft-limiting between two clips to limit the difference of filtering while avoiding artifacts.

### Usage
```python
vszip.LimitFilter(vnode flt, vnode src[, vnode ref, float[] dark_thr=1, float[] bright_thr=1, float[] elast=2, int[] planes=[]])
```
### Parameters:

- flt\
    Filtered clip.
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