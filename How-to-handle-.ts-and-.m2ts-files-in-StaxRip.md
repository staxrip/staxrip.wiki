StaxRip provides several ways to load and handle transport stream files (`.ts` and `.m2ts`).

Some methods could lead to a crash on your source file because there are so many types of `.ts` and `.m2ts` files that the approach of your choice is not appropriate for the file. DVB captures are notoriously difficult to handle because they often contain corrupted stream data. There can be other peculiar cases as well. You can take one of the following actions to remedy the problem in those cases.


## Method 1 - Use the default handler, `ffmpeg: Re-mux (M2)TS to MKV`

Drag and drop your file in StaxRip, then this will use the default preprocessor, `ffmpeg: Re-mux (M2)TS to MKV`.

If `ffmpeg: Re-mux (M2)TS to MKV` is not activated, turn it on as follows:

1. Open `Settings`, go to `Preprocessing`.
2. Turn on `ffmpeg: Re-mux (M2)TS to MKV` handler by toggling on the checkbox.

Your `.ts`/`.m2ts` file will be _remuxed_ (preserving original video/audio/subtitle codecs and qualities) to a single `mkv` file, and StaxRip works on this `mkv` file.

If this works and the converted `mkv` file is loaded successfully, then you may continue. However, if StaxRip throws an error and fails to load the file, then you can consider one of the following methods.


## Method 2 - Disable `ffmpeg: Re-mux (M2)TS to MKV` and load the file as is

1. Open `Settings`, go to `Preprocessing`.
2. Turn off `ffmpeg: Re-mux (M2)TS to MKV` handler by ticking off the checkbox.

Your `.ts`/`.m2ts` file will be loaded as is and an appropriate video source filter for the video stream type (as set in `Settings` > `Source Filters`) will process the video stream.

You can work on each audio stream contained in the source file as is.

But there is one catch: some audio sync issues and crashes were reported with this method in the past. Therefore, use your discretion in this approach.


## Method 3 - Change the handler to `eac3to: Demux` in `Settings` (intermediate users)

1. Open `Settings`, go to `Preprocessing`. You may see another handler for `.ts` and `.m2ts` is disabled by default: `eac3to: Demux`.
2. Turn it on by ticking on the checkbox.
3. Click `Edit...` and add `ts` as one of the Supported Input File Types.

The video/audio/subtitle streams in your `.ts`/`.m2ts` file will be _demuxed_ to separate _files_. If this method succeeds, you can work on the files containing each stream of the source file.


## Method 4 - Using DGIndexNV (advanced users, non-free tool DGDecNV)

DGDecNV is known for having reliable `.ts`/`.m2ts` support, but it's not free. And it requires an Nvidia graphics card, too.
This is why it is not shipped with StaxRip by default.

If you own a licensed copy of this tool, it will allow you to demux your `ts` and `m2ts` files without errors in almost all cases. And if an error occurs, you can visit the developer's forum for assistance.

Here is a complete guide on setting up StaxRip to make use of DGDecNV: [[How to register DGDecNV(DGSource and DGIndexNV) in StaxRip]]


## Other Methods

Remuxing with tsMuxeR or TS-Doctor(non free) might help as well in certain cases.
