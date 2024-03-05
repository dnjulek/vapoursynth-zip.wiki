Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.

### Usage
```python
vszip.PlaneAverage(vnode clipa, int[] exclude [, vnode clipb, int[] planes=[0]])
```
### Parameters:

- clip\
    A clip to process.\
    Gets frame prop named ``psmAvg``.
- exclude\
    List of pixel values that will be ignored during averaging.
- planes\
    Planes to be used.