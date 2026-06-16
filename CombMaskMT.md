This filter produces a mask showing areas that are combed. MTCombMask uses 3-point sampling to determine combing in a pixel.
The thresholds work as following: after calculating the combing value, if it is below thY1, the pixel is set to 0, if above thY2, it is set to 255, and if in between it is linearly remapped from the ``[thY1, thY2]`` range onto a ``0..255`` grayscale ramp.

This means:
- **thY1 == thY2** → a **binary** (0/255) mask.
- **thY1 < thY2** → a **grayscale** mask: combing values inside the band become intermediate gray levels instead of being binarized.

Ported from [AviSynth plugin](http://avisynth.nl/index.php/MTCombMask), with one intentional change: AviSynth floors the in-between band to ``combing_value / 256`` (which is always 0 for 8-bit input, so its mask is effectively binary), whereas this port ramps the band across the two thresholds so unequal ``thY1``/``thY2`` produce a true grayscale mask.

> [!TIP]
> Use ``(thY1=0, thY2=255)`` to disable binarize and get the full grayscale gradient.

### Usage
```python
vszip.CombMaskMT(vnode clip[, int thY1=30, int thY2=30])
```
### Parameters:

- clip\
    A clip to process. It must be in YUV/GRAY 8-bit.
    
- thY1\
    Pixels below thY1 are set to 0.\
    Must be between 0 and 255 and must be <= thY2.\
    Default: 30.
    
- thY2\
    Pixels above thY2 are set to 255.\
    Must be between 0 and 255 and must be >= thY1.\
    Default: 30.