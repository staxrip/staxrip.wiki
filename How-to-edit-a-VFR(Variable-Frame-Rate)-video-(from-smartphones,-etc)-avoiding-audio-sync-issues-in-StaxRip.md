Editing and encoding a video source that has a variable frame rate (VFR), such as videos filmed by smartphones, etc., causes serious Audio/Video sync issues in a lot of cases.

This can be avoided by converting the video to constant frame rate (CFR) at the source filter level. Here is a small guide that explains how to do it with AviSynth in StaxRip:

## 1 - Using FFVideoSource

Select FFVideoSource as source filter.

Edit the source filter (in Code Editor), add to it the FPSnum = 30 parameter (or any **integer** frame rate value), so it looks like that:

`FFVideoSource("%source_file%", cachefile="%source_temp_file%.ffindex", FPSnum = 30)`

You can also use the "num,den" format for non-integer frame rates, let's say 30000/1001 for the NTSC 29.97 fps:

`FFVideoSource("%source_file%", cachefile="%source_temp_file%.ffindex", FPSnum = 30000, FPSden = 1001)`

Alternatively, you may simply right click on the command and select the desired value from the fpsnum,fpsden menu.

This modification of the source filter will convert the video to a CFR video and you'll be able to cut edit it in the preview window of StaxRip, with NO Audio/Video sync issues.

## 2 - Using LWLibavVideoSource

Select LWLibavVideoSource as source filter.

As seen previously, you'll simply need to add the FPSnum and FPSden in the parameters of the source filters.

Here is how the source filter would look after the addition, for a frame rate value of 30000/1001 (NTSC 29.97):

`LWLibavVideoSource("%source_file%", cachefile="%source_temp_file%.lwi", FPSnum = 30000, FPSden = 1001)`

Alternatively, you may simply right click on the command and select the desired value from the fpsnum,fpsden menu.

Note: LSMASHSource, which is related to LWLibavVideoSource, also supports FPSnum,FPSden but has usually some problems with VFR videos.

## 3 - Using DSS2

If for some reason the video cannot be loaded with the previous sources, you may use DSS2 source. It will automatically convert to CFR, but requires DirectShow filters to be installed on your system.
This is not a recommended method, it's a fallback in case you experience problems.