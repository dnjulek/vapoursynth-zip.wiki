Welcome to the vapoursynth-zip wiki!

## CPU & Vulkan GPU Support

Starting with VapourSynth R82 (API 4.3), `vszip` includes native Vulkan 1.4 compute backends alongside its CPU SIMD kernels:
- **CPU + GPU** filters accept `vnode:all` and automatically dispatch to the CPU or Vulkan GPU backend based on input clip residency (pass a GPU clip via `clip.std.GPUUpload()` and bring it back with `.std.GPUDownload()`). Mixing CPU and GPU clips in the same filter call is rejected.
- **GPU** filters accept `vnode:gpu` (VapourSynth automatically inserts `std.GPUUpload()` if you pass a CPU clip).
- **CPU** filters run on the CPU (`vnode`).

# FILTERS
- [AdaptiveBinarize](AdaptiveBinarize): based on [OpenCV's Adaptive Thresholding](https://docs.opencv.org/5.x/d7/d4d/tutorial_py_thresholding.html).
- [AdaptiveGrainMask](AdaptiveGrainMask): Luma-adaptive grain mask, port of kageru's [adaptivegrain](https://github.com/Irrational-Encoding-Wizardry/adaptivegrain).
- [BilateralDirect](BilateralDirect) *(CPU + GPU)*: Direct 2D spatial-range bilateral filter, port of [VapourSynth-BilateralGPU](https://github.com/WolframRhodium/VapourSynth-BilateralGPU).
- [BilateralDither](BilateralDither): Port of `Dither_bilateral16` from [AviSynth's Dither tools](http://avisynth.nl/index.php/Dither_tools#Dither_bilateral16).
- [BilateralRecursive](BilateralRecursive): A faster version of [VapourSynth-Bilateral](https://github.com/HomeOfVapourSynthEvolution/VapourSynth-Bilateral) (PBFIC / truncated recursive bilateral; formerly `Bilateral`).
- [BM3D](BM3D) *(CPU + GPU)*: Block-matching 3D denoiser, port of [BM3DCUDA](https://github.com/WolframRhodium/VapourSynth-BM3DCUDA).
- [BoxBlur](BoxBlur): A faster version of [std.BoxBlur](https://www.vapoursynth.com/doc/functions/video/boxblur.html).
- [Butteraugli](Butteraugli): Image metric [Butteraugli](https://github.com/libjxl/libjxl/tree/main/lib/jxl/butteraugli), port of libjxl's.
- [Checkmate](Checkmate): Spatial and temporal dot crawl reducer [from AviSynth](https://github.com/tp7/checkmate).
- [CLAHE](CLAHE): Contrast Limited Adaptive Histogram Equalization [from OpenCV](https://docs.opencv.org/5.x/d5/daf/tutorial_py_histogram_equalization.html).
- [ColorMap](ColorMap): A port of the [OpenCV ColorMap](https://docs.opencv.org/5.x/d3/d50/group__imgproc__colormap.html).
- [CombMask](CombMask): Combing mask filter [from AviSynth](http://avisynth.nl/index.php/CombMask).
- [CombMaskMT](CombMaskMT): Port of MTCombMask [from AviSynth](http://avisynth.nl/index.php/MTCombMask).
- [Compress](Compress): Adds MPEG-2 / JPEG compression artifacts (8x8 DCT quantization round-trip).
- [DebandF3K](DebandF3K): A faster version of [neo_f3kdb](https://github.com/HomeOfAviSynthPlusEvolution/neo_f3kdb) with float support (formerly `Deband`).
- [DebandPlacebo](DebandPlacebo) *(CPU + GPU)*: Multi-iteration radial debanding, grain, and dithering ported from libplacebo.
- [DFTTest](DFTTest) *(CPU + GPU)*: 2D/3D frequency-domain denoiser.
- [Dither](Dither): Bit-depth conversion with dithering, port of [fmtconv](https://gitlab.com/EleonoreMizo/fmtconv/)'s `bitdepth` plus [zimg](https://github.com/sekrit-twc/zimg) modes.
- [EEDI3](EEDI3) *(CPU + GPU)*: Edge-directed interpolation (`EEDI3` and horizontal `EEDI3H`), more than twice as fast as [eedi3m](https://github.com/HomeOfAviSynthPlusEvolution/EEDI3).
- [FGrain](FGrain) *(GPU)*: Vulkan film-grain synthesis filter (`GRAYS`).
- [GaussBlur](GaussBlur) *(GPU)*: Separable 2D Vulkan Gaussian blur.
- [ImageRead](ImageRead): Load image using [Zig Image library](https://github.com/zigimg/zigimg).
- [Limiter](Limiter): A faster version of [core.std.Limiter](https://www.vapoursynth.com/doc/functions/video/limiter.html).
- [LimitFilter](LimitFilter): Performs a soft-limiting between two clips to limit the difference of filtering while avoiding artifacts.
- [MosquitoNR](MosquitoNR): Port from AviSynth's [MosquitoNR](http://avisynth.nl/index.php/MosquitoNR).
- [NLMeans](NLMeans) *(CPU + GPU)*: Spatio-temporal non-local means denoiser, compatible with [KNLMeansCL](https://github.com/Khanattila/KNLMeansCL).
- [NNEDI3](NNEDI3) *(CPU + GPU)*: Neural-network edge-directed interpolation (deinterlacer / 2x vertical doubler).
- [PackRGB](PackRGB): Planar to interleaved RGB filter.
- [PlaneAverage](PlaneAverage): Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.
- [PlaneMinMax](PlaneMinMax): Vapoursynth [PlaneStats](https://www.vapoursynth.com/doc/functions/video/planestats.html) with threshold.
- [Resample](Resample) *(GPU)*: Vulkan 2D separable and polar (EWA) resampler with optional linearization and sigmoidization.
- [RFS](RFS): Replace frames plugin.
- [SSIMULACRA2](SSIMULACRA2) *(CPU + GPU)*: Image metric [SSIMULACRA2](https://github.com/cloudinary/ssimulacra2).
- [Tonemap](Tonemap): HDR (HDR10, HLG, Dolby Vision with FEL) tone and gamut mapping on the CPU, port of [vs-placebo](https://github.com/Lypheo/vs-placebo)'s Tonemap.
- [WNNM](WNNM): Weighted Nuclear Norm Minimization denoiser, a dependency-free port of [VapourSynth-WNNM](https://github.com/WolframRhodium/VapourSynth-WNNM).
- [XPSNR](XPSNR): Image metric [XPSNR](https://github.com/fraunhoferhhi/xpsnr).
