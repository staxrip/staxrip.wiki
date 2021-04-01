`JPSDR` is a merged collection of the following AviSynth+ plugin libraries, and thus a prerequisite for a lot of AviSynth+ filters.

```
AutoYUY2
NNEDI3
ResampleMT
aWarSharpMT
HDRTools
```

`**QTGMC**` is one of the filters that depend heavily on `JPSDR` for video processing in StaxRip.

However, StaxRip ships with a `JPSDR` build that supports up to `AVX` instructions for CPU considering backward compatibility for old CPU architectures.

If your CPU is relatively modern and supports `AVX2` as well, you can optimize the `JPSDR` library file as follows.


## STEP 1: Check if your CPU supports `AVX2`

Download _CPU-Z_ from [here](https://www.cpuid.com/softwares/cpu-z.html).

Download the portable ZIP·ENGLISH version and unzip it to any place where you have write permission.

Run `cpuz_x64.exe` and see if your CPU supports `AVX2`.

![AVX2 check](https://i.imgur.com/taOa0HQ.jpg)


If your CPU supports `AVX2`, then you can go on with the following steps.


## STEP 2: Replace `plugins_JPSDR.dll` with the `AVX2` version

Download `plugins_JPSDR_vX_X_X.7z` from [here](https://github.com/jpsdr/plugins_JPSDR/releases).

Extract `plugins_JPSDR.dll` in `\x64\Release_clang_W7_AVX2\` and replace the old `dll` with this new one.
(`Clang`: compiler name, `W7`: Windows 7 or later, `AVX2`: supports `AVX2` as well)

![Extract plugins_JPSDR.dll](https://i.imgur.com/sLDm8FF.jpg)

(The old `dll` file is in `<StaxRip-Folder>\Apps\Plugins\AVS\JPSDR\plugins_JPSDR.dll`.)


## STEP 3: Update `JPSDR` version info in `Apps Manager`

Go to `Apps Manager(F9)` and update `JPSDR` version info as follows:

```
<JPSDR-version-number> Clang W7 AVX2
```

![Update JPSDR info](https://i.imgur.com/ITEYxRR.jpg)

Now you can make most out of your CPU.