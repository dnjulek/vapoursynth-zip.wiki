Welcome to the vapoursynth-zip wiki!

# FILTERS
- [AdaptiveBinarize](AdaptiveBinarize): based on [OpenCV's Adaptive Thresholding](https://docs.opencv.org/5.x/d7/d4d/tutorial_py_thresholding.html).
- [AdaptiveGrainMask](AdaptiveGrainMask): Luma-adaptive grain mask, port of kageru's [adaptivegrain](https://github.com/Irrational-Encoding-Wizardry/adaptivegrain).
- [Bilateral](Bilateral): A faster version of [VapourSynth-Bilateral](https://github.com/HomeOfVapourSynthEvolution/VapourSynth-Bilateral).
- [BilateralDither](BilateralDither): Port of `Dither_bilateral16` from [AviSynth's Dither tools](http://avisynth.nl/index.php/Dither_tools#Dither_bilateral16).
- [BoxBlur](BoxBlur): A faster version of [std.BoxBlur](https://www.vapoursynth.com/doc/functions/video/boxblur.html).
- [Checkmate](Checkmate): Spatial and temporal dot crawl reducer [from AviSynth](https://github.com/tp7/checkmate).
- [CLAHE](CLAHE): Contrast Limited Adaptive Histogram Equalization [from OpenCV](https://docs.opencv.org/5.x/d5/daf/tutorial_py_histogram_equalization.html).
- [ColorMap](ColorMap): A port of the [OpenCV ColorMap](https://docs.opencv.org/5.x/d3/d50/group__imgproc__colormap.html).
- [CombMaskMT](CombMaskMT): Port of MTCombMask [from AviSynth](http://avisynth.nl/index.php/MTCombMask).
- [Compress](Compress): Adds MPEG-2 / JPEG compression artifacts (8x8 DCT quantization round-trip) ported bit-faithfully from [FFmpeg](https://ffmpeg.org/).
- [Dither](Dither): Bit-depth conversion with dithering, port of [fmtconv](https://gitlab.com/EleonoreMizo/fmtconv/)'s `bitdepth` plus [zimg](https://github.com/sekrit-twc/zimg) modes.
- [EEDI3](EEDI3): Edge-directed interpolation, more than twice as fast as [eedi3m](https://github.com/HomeOfAviSynthPlusEvolution/EEDI3).
- [ImageRead](ImageRead): Load image using [Zig Image library](https://github.com/zigimg/zigimg).
- [Limiter](Limiter): A faster version of [core.std.Limiter](https://www.vapoursynth.com/doc/functions/video/limiter.html).(https://github.com/fraunhoferhhi/xpsnr).
- [LimitFilter](LimitFilter): Performs a soft-limiting between two clips to limit the difference of filtering while avoiding artifacts.
- [MosquitoNR](MosquitoNR): Port from AviSynth's [MosquitoNR](http://avisynth.nl/index.php/MosquitoNR).
- [PackRGB](PackRGB): Planar to interleaved RGB filter.
- [PlaneAverage](PlaneAverage): Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.
- [PlaneMinMax](PlaneMinMax): Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.
- [RFS](RFS): Replace frames plugin.
- [SSIMULACRA2](SSIMULACRA2): Image metric [SSIMULACRA2](https://github.com/cloudinary/ssimulacra2).
- [XPSNR](XPSNR): Image metric [XPSNR](https://github.com/fraunhoferhhi/xpsnr).

# BENCHMARK

```py
src = core.std.BlankClip(None, 1920, 1080, vs.YUV420P16, 5000)

src.bilateral.Bilateral(ref=None, sigmaS=2, sigmaR=2, planes=[0,1,2]).set_output(1) 
# Output 5000 frames in 43.35 seconds (115.35 fps)
src.vszip.Bilateral(ref=None, sigmaS=2, sigmaR=2, planes=[0,1,2]).set_output(2) 
# Output 5000 frames in 35.37 seconds (141.36 fps)

src.std.BoxBlur(hradius=13, hpasses=1, vradius=13, vpasses=1).set_output(3) 
# Output 5000 frames in 16.74 seconds (298.60 fps)
src.vszip.BoxBlur(hradius=13, hpasses=1, vradius=13, vpasses=1).set_output(4) 
# Output 5000 frames in 4.78 seconds (1046.11 fps)

src.std.BoxBlur(hradius=13, hpasses=5, vradius=13, vpasses=5).set_output(5) 
# Output 5000 frames in 76.72 seconds (65.17 fps)
src.vszip.BoxBlur(hradius=13, hpasses=5, vradius=13, vpasses=5).set_output(6) 
# Output 5000 frames in 13.62 seconds (367.01 fps)
```