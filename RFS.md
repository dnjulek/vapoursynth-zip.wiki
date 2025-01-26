Replace frames plugin.

Differences from [remap](https://github.com/Irrational-Encoding-Wizardry/Vapoursynth-RemapFrames):
- Works with different length clips.
- Doesn't use string.

### Usage
```python
vszip.RFS(vnode clipa, vnode clipb, int[] frames [, bool mismatch=False, int[] planes])
```
### Parameters:

- clipa\
    Original clip.
    
- clipb\
    Replacement clip.
    
- frames\
    Frames to be replaced (list).

- mismatch\
    Allows variable format.

- planes\
    Specifies which planes will be processed.\
    Unprocessed planes will be copied from "clipa".