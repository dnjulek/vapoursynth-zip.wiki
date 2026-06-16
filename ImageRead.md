Load image using [Zig Image library](https://github.com/zigimg/zigimg).

[Supported image formats](https://github.com/zigimg/zigimg?tab=readme-ov-file#supported-image-formats)

### Usage
```python
vszip.ImageRead(string[] path[, bool validate=False])
```
### Parameters:

- path:\
    Path to image file. It can be a local filesystem path or a URL.\
    A path beginning with ``http://`` or ``https://`` (case-insensitive) is downloaded over HTTP(S); anything else is read from the local filesystem (relative to the current working directory).\
    It can be a list of images, which will be transformed into a clip. Local paths and URLs may be mixed freely in the same list.
- validate:\
    If path has multiple images, the compatibility will be checked before load to clip.

### Examples
```python
# Local file
clip = core.vszip.ImageRead("image.png")

# Remote image over HTTPS
clip = core.vszip.ImageRead("https://example.com/image.png")

# A clip built from a mix of local and remote images
clip = core.vszip.ImageRead(["frame0.png", "https://example.com/frame1.png"])
```

> [!NOTE]
> Redirects are followed automatically (up to 3), but the final response must have HTTP status ``200 OK`` — otherwise (e.g. 404) the load fails. The downloaded bytes are decoded exactly like a local file, so the same [supported image formats](https://github.com/zigimg/zigimg?tab=readme-ov-file#supported-image-formats) apply.

