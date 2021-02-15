The following applications have a UTF-8 manifest to enable full Unicode support for AviSynth on Windows 10 1903 or later:

- avs2pipemod.exe StaxRip Mod
- mpv.exe
- mpvnet.exe
- NVEnc.exe
- StaxRip.exe
- x264.exe Vanilla/Original
- x265.exe Asuna/DJATOM/Patman Mod

For applications without UTF-8 manifest like ffmpeg it's possible to enable UTF-8 support system wide in the administrative language settings of Windows 10 1903.

Developers can find the required manifest here:

https://github.com/DJATOM/x265-aMod/blob/aMod-3.4-new/source/x265res.manifest.in

More resources can be found here:

https://github.com/staxrip/staxrip/wiki/Windows-10-long-path-support