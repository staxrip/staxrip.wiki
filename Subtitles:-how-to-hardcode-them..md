Hardcoding the subtitles to your video could be done in several ways, although it is recommended not the harcode them, i.e. just multiplex them to the container file, here is how to hardcode them:

### Method 1 - AviSynth (ONLY FOR 8 BIT SOURCES)

Due to a limitation of the AviSynth version of the Subtitles filter, this option only works for 8 bit sources.
Of course you can downgrade a 10 Bit video to 8 bits, but this not recommended.

Press Ctrl+H, browse to the subtitles file.
You can check the subtitles are displayed in the preview window.

### Method 2 - Vapoursynth (ALL BIT DEPTHS)

Switch to VapourSynth (Click on "AVS Filters" in the main interface, select "Filter Setup", choose "VapourSynth").

Press Ctrl+H, browse to the subtitle file.
You can check the subtitles are displayed in the preview window.


## Important Note:

To allow special characters in the subtitles to be displayed correctly, they must be saved with the **UTF-8 with BOM** encoding.
You can use the Subtitle Edit App included to do so.