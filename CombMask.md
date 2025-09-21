Comb mask from TIVTC/TFM plugin.

Ported from [AviSynth plugin](http://avisynth.nl/index.php/CombMask)

### Usage
```python
vszip.CombMaskMT(vnode clip[, cthresh: int = 6, mthresh: int = 9, expand: bool = True, metric: int = 0])
```
### Parameters:

- clip\
    A clip to process. It must be in YUV/GRAY 8-bit.
    
- cthresh\
    Spatial combing threshold.\
    Default: 6.
    
- mthresh\
    Motion adaptive threshold.\
    Default: 9.

- expand\
    Assume left and right pixels of combed pixel as combed too.\
    Default: True.

- metric\
    Sets which spatial combing metric is used to detect combed pixels.\
    Metric 0 is what TFM used previous to v0.9.12.0.\
    Metric 1 is from Donald Graft's decomb.dll.\
    Default: 0.