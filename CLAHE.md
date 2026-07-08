Contrast Limited Adaptive Histogram Equalization [from OpenCV](https://docs.opencv.org/5.x/d5/daf/tutorial_py_histogram_equalization.html).

### Usage
```python
vszip.CLAHE(vnode clip[, int limit=7, int[] tiles=3])
```
### Parameters:

- clip\
    A clip to process. 8-16 bit integer only.
- limit\
    Threshold for contrast limiting.\
    For the 16 bit clip to have the same result as the 8 bit clip you have to multiply the limit by 256.
- tiles\
    Tile size for histogram equalization.\
    Can be an `int` or an `int array` specifying the size of both sides.

Example: [clahe_edgemask](https://github.com/dnjulek/jvsfunc/blob/0200b4fe464557fb62ea1abdc04e6851b683bf2e/jvsfunc/mask.py#L16-L40)