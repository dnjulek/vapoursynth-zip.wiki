Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.

### Usage
```python
vszip.PlaneAverage(vnode clipa, int[] exclude [, vnode clipb, int[] planes=[0], string prop="psm"])
```
### Parameters:

- clipa\
    A clip to process.\
    Gets frame prop named ``psmAvg``.
- exclude\
    List of pixel values that will be ignored during averaging.
- clipb\
    A clip to compare.\
    Gets frame prop named ``psmDiff``.
- planes\
    Planes to be used.
- prop\
    Name of the property to be used.