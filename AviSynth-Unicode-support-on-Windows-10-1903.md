**All** AviSynth apps used by StaxRip have a UTF-8 manifest to enable full Unicode support for AviSynth on Windows 10 1903 or higher:

- avs2pipemod.exe (StaxRip Mod)
- ffmpeg.exe (Patman Build/Mod)
- mpv.exe
- mpvnet.exe
- NVEnc.exe
- QSVEnc.exe
- StaxRip.exe
- VCEEnc.exe
- x264.exe (Vanilla/Original)
- x265.exe (Asuna/DJATOM/Patman Mod)

On Windows 10 1903 or higher all these apps expect AviSynth scripts to be UTF-8 encoded, ANSI encoded scripts will cause errors.

It is possible to enable UTF-8 support system wide in the administrative language settings of Windows 10 1903 or higher, then all existing AviSynth tools support UTF-8 encoded AviSynth scripts.

Developers can find the required manifest here:

https://github.com/DJATOM/x265-aMod/blob/aMod-3.4-new/source/x265res.manifest.in

The tool Resource Hacker can display the application manifest.

More resources can be found here:

https://github.com/staxrip/staxrip/wiki/Windows-10-long-path-support