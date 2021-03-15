StaxRip allows several ways to load and handle .ts and .m2ts files.
Some methods could lead to a crash, so in that case, you take one of the following actions to remediate to the problem.

## Method 1 - Use the default handlers

Simply drag and drop your file in StaxRip, this will use the default behavior, which is:
- ts files are remuxed to mkv by FFMpeg
- m2ts files are remuxed to mkv by Eac3To

If this works and the file is loaded, then you may continue. However, if StaxRip throws an error and fails to load the file, then you need to consider one of the following methods.

## Method 2 - Change the handler, easy way without changing StaxRip settings

If Method 1 failed, then you'll most certainly get Staxrip work by changing the extension of your file:
- if your file is a .ts -> change the extension to .m2ts
- if your file is a .m2ts -> change the extension to .ts

After that, drag and drop your file again in StaxRip, it should load successfully. 

## Method 3 - Change the handlers in StaxRip's settings (advanced users)
Open StaxRip, open Settings, go to tab "Preprocessing"
You may decide to change both entries: 
- ffmpeg: Re-mux TS to MKV. Edit it so it becomes "Remux **M2TS** to MKV" and edit the Input File Types so it becomes `m2ts` instead of `ts`.
- eac3to: Demux (m2ts -> h264, mkv, m2v). Edit it so it becomes "Demux (**ts** -> h264, mkv, m2v)", and edit the Input File Types so it becomes `ts` instead of `m2ts`.


