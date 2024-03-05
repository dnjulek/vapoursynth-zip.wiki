Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.

### Usage
```python
vszip.PlaneAverage(vnode clip, int[] value_exclude [, int plane=0, string prop='psmAvg'])
```
### Parameters:

- clip\
    A clip to process.\
    Gets frame prop named ``psmAvg``.
- value_exclude\
    List of pixel values that will be ignored during averaging.
- plane\
    Plane to be used.
- prop\
    Name of the property to be used.