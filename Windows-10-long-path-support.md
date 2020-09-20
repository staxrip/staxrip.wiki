8.3 filename workaround
-----------------------

StaxRip has limited support for 8.3 filenames to workaround the 260 character limitation of Windows file paths.

A problem with 8.3 filenames is not all drives have 8.3 filename support enabled by default because it has a negative performance impact. It's enabled by default on the C drive so maybe the performance is not so bad.

Not all but only the most important staxrip features support the 8.3 filename workaround, more can be added by request.

[Info about 8.3 filenames](https://helgeklein.com/blog/2008/09/why-disabling-the-creation-of-83-dos-file-names-will-not-improve-performance-or-will-it/)

[fsutil 8dot3name](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-8dot3name)


Prefix workaround
-----------------

Many WinAPIs support a long path workaround by prefixing the path with `\\?\`. This is only supported by a few tools like ffmpeg and StaxRip uses it only for the most important features, more can be added by request.


Long path support in Windows 10
-------------------------------

Long path support is disabled by default in Windows 10, it can be enabled but will only work for tools that actually support it, most tools don't support long paths.

StaxRip supports long paths but it does not help because most of the tools used by StaxRip don't support long paths.

[AviSynth](https://github.com/AviSynth/AviSynthPlus/issues/187) will support it in the next release.

[mkvtoolnix](https://gitlab.com/mbunkus/mkvtoolnix/-/issues/2916) supports it since v50.

[x264](https://code.videolan.org/videolan/x264/-/merge_requests/37) has a merge request so it will likely be soon supported.

avs2pipemod supports long paths.


Requests and Status
-------------------

[MP4Box](https://github.com/gpac/gpac/issues/1589)  
Prefix workaround not working.

[x265](https://bitbucket.org/multicoreware/x265_git/issues/569/windows-10-long-path-support)  
Prefix workaround not working.

[VapourSynth](https://github.com/vapoursynth/vapoursynth/issues/629)  
Prefix workaround not working.

[ffmpeg](https://trac.ffmpeg.org/ticket/8885#ticket)  
Prefix workaround does work but staxrip implements it only for the most important ffmpeg features, more can be added on request.

[avsmeter](https://forum.doom9.org/showthread.php?p=1923853#post1923853)  
Prefix workaround not working, author is working on the request.

[eac3to](https://forum.doom9.org/showthread.php?p=1923907#post1923907)  
Prefix workaround does work but staxrip implements it only for the most important eac3to features, more can be added on request.

[fdkaac](https://github.com/nu774/fdkaac/issues/42)  
Prefix workaround does work and is used by StaxRip.


Manifests
---------

x264  
https://code.videolan.org/gramner/x264/-/blob/win10_long_path/x264res.manifest

staxrip  
https://raw.githubusercontent.com/staxrip/staxrip/master/My%20Project/app.manifest

mkvtoolnix  
https://gitlab.com/mbunkus/mkvtoolnix/-/raw/main/src/extract/manifest.xml.erb

mpv  
https://raw.githubusercontent.com/mpv-player/mpv/master/osdep/mpv.exe.manifest

mpv.net  
https://raw.githubusercontent.com/stax76/mpv.net/master/mpv.net/app.manifest


Code
----

https://code.videolan.org/videolan/x264/-/merge_requests/37

https://gitlab.com/mbunkus/mkvtoolnix/-/commit/9cdae214ae5055aa2b0c218fccff96b862d3746f