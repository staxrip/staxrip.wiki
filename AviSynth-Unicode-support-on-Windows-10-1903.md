The following AviSynth apps have a UTF-8 manifest to enable full Unicode support for AviSynth on Windows 10 1903 or later:

- avs2pipemod.exe (StaxRip Mod)
- mpv.exe
- mpvnet.exe
- NVEnc.exe
- QSVEnc.exe
- StaxRip.exe
- VCEEnc.exe
- x264.exe (Vanilla/Original)
- x265.exe (Asuna/DJATOM/Patman Mod)

On Windows 10 1903 all these apps expect AviSynth scripts to be UTF-8 encoded, ANSI encoded scripts will cause errors.

ffmpeg is the only AviSynth app used by StaxRip that doesn't have a UTF-8 manifest, and therefore only supports ANSI encoded scripts.

It is possible however to enable UTF-8 support system wide in the administrative language settings of Windows 10 1903, then even ffmpeg supports UTF-8 encoded AviSynth scripts.

Developers can find the required manifest here:

https://github.com/DJATOM/x265-aMod/blob/aMod-3.4-new/source/x265res.manifest.in

More resources can be found here:

https://github.com/staxrip/staxrip/wiki/Windows-10-long-path-support