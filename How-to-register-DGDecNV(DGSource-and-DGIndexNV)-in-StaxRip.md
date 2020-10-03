DGIndexNV and DGSource are packaged as DGDecNV, and it is a non-free program you need to buy for $15.
This page shows how to register DGDecNV in StaxRip using the macro `%settings_dir%` to keep the original program app structure intact.

# Unzip your licensed copy of DGDecNV
1. Click Tools > Folders > Settings and go to Plugins > Dual.

![](https://i.imgur.com/zBu4acB.jpg)

2. Unzip your licensed copy of DGDecNV folder there.

![](https://i.imgur.com/FaD1pb1.jpg)

So your DGDecNV folder becomes `%settings_dir%Plugins\Dual\DGDecNV`.

# Register DGSource as a source filter
1. Add DGSource in AVS Filters > Profiles

![](https://i.imgur.com/TR3XRNV.jpg)

2. Under the **[Source]** section, add the following lines with an empty line above and below:

```
DGSource =
    LoadPlugin("%settings_dir%Plugins\Dual\DGDecNV\DGDecodeNV.dll")
    DGSource("%source_file%")
```

![](https://i.imgur.com/u8Vqrbr.jpg)

3. Go to Tools > Settings, and register DGSource as a source filter for _dgi_.

![](https://i.imgur.com/7M3a40n.jpg)

For VapourSynth, switch to VapourSynth and repeat similar steps as follows:

![](https://i.imgur.com/t7bale8.jpg)

![](https://i.imgur.com/Pa4m2kE.jpg)

![](https://i.imgur.com/qfFsZDE.jpg)

```
DGSource =
    core.std.LoadPlugin(r"%settings_dir%Plugins\Dual\DGDecNV\DGDecodeNV.dll")
    clip = core.dgdecodenv.DGSource(r"%source_file%")
```

![](https://i.imgur.com/52qgr1y.jpg)

# Register DGIndexNV as a preprocessor
Under **Preprocessing** in Settings, register DGIndexNV as a command line demuxer.

![](https://i.imgur.com/6hpt6xQ.jpg)

You can create 2 types of demuxers with DGIndexNV _depending on the input file types_.

## Index, No demux

![](https://i.imgur.com/x3xI2bw.jpg)

Command: `"%settings_dir%Plugins\Dual\DGDecNV\DGIndexNV.exe"`

Arguments: `-i %source_files_comma% -o "%temp_file%.dgi" -h`


## Index & Demux

![](https://i.imgur.com/aI0Ntso.jpg)

Command: `"%settings_dir%Plugins\Dual\DGDecNV\DGIndexNV.exe"`

Arguments: `-i %source_files_comma% -o "%temp_file%.dgi" -a -h`


You can give a higher priority to DGIndexNV in preprocessing specific input file types by moving DGIndexNV items up in the list.

![](https://i.imgur.com/mKEEerY.jpg)

And of course you can activate/deactivate DGIndexNV by checking/unchecking the DGIndexNV items.

Depending on your situation, you may want to add _additional input file types_. See [this](https://forum.doom9.org/showpost.php?p=1913795&postcount=1914).