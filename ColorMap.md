This is a port of the [OpenCV ColorMap](https://docs.opencv.org/5.x/d3/d50/group__imgproc__colormap.html).\
By default [Google's Turbo](https://ai.googleblog.com/2019/08/turbo-improved-rainbow-colormap-for.html) is used.

### Usage
```python
vszip.ColorMap(vnode clip [, int color=20])
```
### Parameters:

- clip\
    Only Gray8 format is supported.
 
- color\
    Color map type, 22 types are available, can be found in the image below, or in OpenCV doc.



<details>
  <summary>ColormapTypes image</summary>
  
![ColormapTypes](https://i.imgur.com/rsJyjAt.png)
  
</details>
