First, Dolby Vision has two major type of profiles. The Single-Layer profiles and the Double-Layer profiles.

The Single-Layer profiles are base on a single video stream, therefore it can make sense to re-encode them (usually to reduce the size).
The currently known Single Layer profiles are 5, 8.1 and 8.2.

Other profiles are Dual-Layer profiles where there are two complementary video streams: _Base-layer_ (UHD), and _Enhancement-Layer_ (FHD).
Re-encoding Dual Layer material makes less sense.


Dolby Vision video streams use dynamic metadata, which you will need to extract from the source video prior to encoding. This data must be extracted to a file known as the RPU file, using dovi_tool by Quietvoid. Get dovi_tool and its documentation [here](https://github.com/quietvoid/dovi_tool).

Basically, the syntax is:

    dovi_tool extract-rpu video.hevc


This will extract the RPU data from your source `.hevc` stream to a file called `RPU.bin`

Once you get this file, drop the source video in StaxRip, then open x265 encoder options and go to the section `Bitstream` where you will find the setting for `Dolby Vision Profile`, and the entry `Dolby Vision RPU` which allows you to browse to the newly extracted file `RPU.bin`, as shown below:

![Image showing where to set the Dolby Vision dynamic metadata file](https://i.imgur.com/o995bMz.png)

Once you have browsed to the file `RPU.bin`, and set the correct value of `Dolby Vision Profile`, validate and begin your encoding.

If the stream uses also HDR10+ data (usually profile 8.1), then you need to also extract and inject the HDR10+ Info File as explained in this guide:
[[Encoding Dynamic HDR10plus­ with StaxRip using x265 or NVEnc.H265]] 


### External Informative Links
- https://codecalamity.com/encoding-uhd-4k-hdr10-videos-with-ffmpeg/
- https://avdisco.com/t/demystifying-dolby-vision-profile-levels-dolby-vision-levels-mel-fel/95
