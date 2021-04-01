By default, AviSynth+ is single-threaded. This how-to document shows how to set up a simple StaxRip _template_ that enables multi-threading for QTGMC and can be used for later QTGMC jobs.


## Step 1: Set filter MT mode to `MT_MULTI_INSTANCE`

This step makes all filters that don't have an MT(multi-thread) mode explicitly use mode 2(`MT_MULTI_INSTANCE`) by default - via `SetFilterMTMode` filter.
(For reference, read [this document](http://avisynth.nl/index.php/SetFilterMTMode).)

Since StaxRip does not allow users to put a filter _before_ the source filter, we need to put `SetFilterMTMode` in `Options` > `Filters` as follows:

![](https://i.imgur.com/X7LuOcq.jpg)

```
SetFilterMTMode("DEFAULT_MT_MODE", 2)
```

## Step 2: Activate `QTGMC`

Toggle on the `QTGMC` item in the filter list.

![](https://i.imgur.com/SSeMZLZ.jpg)


## Step 3: Add `Prefetch`

Add `Prefetch` filter at the end.

![](https://i.imgur.com/CEa5hby.jpg)

Enter the number of threads to use. (Default: (number of logical cores in the system) + 1)

![](https://i.imgur.com/dWpIZpS.jpg)


## Step 4: Customize `QTGMC` for multi-threading

Click `Edit Code...` and customize `QTGMC` for multi-threading.

![](https://i.imgur.com/vtwf95p.jpg)

![](https://i.imgur.com/8BHKkMx.jpg)

`EdiThreads=Y`, where `Y` is about half number of cores. Tweak upwards or downwards but don't choose `0`.

At this stage, it is _**strongly** recommended_ to refer to the [`QTGMC` manual in AviSynth Wiki](http://avisynth.nl/index.php/QTGMC) for other customizable options.


## Step 5: Preview script code for double check (optional)

![](https://i.imgur.com/nYSWNCo.jpg)

![](https://i.imgur.com/jFbfN6S.jpg)

You will see all the prerequisite plug-ins are automatically loaded by StaxRip.

This is the actual script that will be used by AviSynth+ (with the source filter replaced by the one set in `Settings` after a source file is loaded) for serving the video stream data to the encoder.


## Step 6: Save as a template for later use

![](https://i.imgur.com/WypBTGd.jpg)

![](https://i.imgur.com/rRyUIQP.jpg)

(For example, `Multi-threaded QTGMC`)

Now whenever you need to do a `QTGMC` job, you can load this template and work based on it.

![](https://i.imgur.com/uBdFtqG.jpg)
