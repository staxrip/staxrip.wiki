# Download & unzip the filter files

Download **DGTonemap** and **DGHDRtoSDR** from the [developer's site](http://rationalqm.us/mine.html) or [here](http://rationalqm.us/hdr/) to get latest versions including **DGHDRtoSDR v1.4**.

(Make sure to put x64 versions if your system is x64.)

DGTonemap supports AviSynth only while DGHDRtoSDR supports both AviSynth and VapourSynth (dual mode).

Recommended places for the filters are as follows:

```
%settings_dir%Plugins\AviSynth\DGTonemap.dll
%settings_dir%Plugins\Dual\DGHDRtoSDR\DGHDRtoSDR.dll
```

You can find your `%settings_dir%` by clicking Tools > Folders > Settings menu.

Of course, you can always save the filters in other places. But somewhere under `%settings_dir%` is recommended in order to preserve the program folder structure as it is shipped.

Now open an empty StaxRip window and do the following setup.

# AviSynth filters

Open and edit AVS profiles:

![](https://i.imgur.com/TR3XRNV.jpg)

## DGTonemap

Replace the existing code related to DGTonemap under the **[Color]** section with a new code snippet as follows:

![](https://i.imgur.com/WptvKF8.jpg)

```
HDRCore | DGTonemap =
    LoadPlugin("%settings_dir%Plugins\AviSynth\DGTonemap.dll")
    $select:msg:Select the Tone Map You Wish to Use;DGReinhard|DGReinhard();DGHable|DGHable()$
```

## DGHDRtoSDR

Add the following item related to DGHDRtoSDR under the **[Color]** section:

![](https://i.imgur.com/4MxWp7i.jpg)

```
DGHDRtoSDR =
    LoadPlugin("%settings_dir%Plugins\Dual\DGHDRtoSDR\DGHDRtoSDR.dll")
    DGHDRtoSDR(mode="$select:msg:Select Transfer Function;Perceptual Quantizer|pq;Hybrid Log Gamma|hlg$", white=$enter_text:Enter Overall Brightness in Integer (max 2,000 for PQ, max 10,000 for HLG)$)
```

# VapourSynth filters

Change the filters type from AviSynth to VapourSynth by clicking **Filter Setup** ⇨ **VapourSynth**:

![](https://i.imgur.com/t7bale8.jpg)

Open and edit VS profiles:

![](https://i.imgur.com/Pa4m2kE.jpg)

## DGHDRtoSDR

Add the following item related to DGHDRtoSDR under the **[Color]** section:

![](https://i.imgur.com/K4i8dL4.jpg)

```
DGHDRtoSDR =
    core.std.LoadPlugin(r"%settings_dir%Plugins\Dual\DGHDRtoSDR\DGHDRtoSDR.dll")
    clip = core.dghdrtosdr.DGHDRtoSDR(clip, mode="$select:msg:Select Transfer Function;Perceptual Quantizer|pq;Hybrid Log Gamma|hlg$", white=$enter_text:Enter Overall Brightness in Integer (max 2,000 for PQ, max 10,000 for HLG)$)
```

You can always edit the profiles code by referring to the [StaxRip macros document](https://staxrip.readthedocs.io/macros.html).