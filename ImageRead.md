Load image using [Zig Image library](https://github.com/zigimg/zigimg).

[Supported image formats](https://github.com/zigimg/zigimg?tab=readme-ov-file#supported-image-formats)

### Usage
```python
vszip.ImageRead(string[] path[, bool validate=False])
```
### Parameters:

- path:\
    Path to image file.\
    It can be a list of images, which will be transformed into a clip.
- validate:\
    If path has multiple images, the compatibility will be checked before load to clip.
    
