8.3 filename workaround
-----------------------

StaxRip has limited support for 8.3 filenames to work around the 260 character limitation of Windows file paths.

A problem with 8.3 filenames is not all drives have 8.3 filename support enabled by default because it has a negative performance impact.

Not all but only the most important staxrip features support the 8.3 filename workaround, more can be added by request.

[Info about 8.3 filenames](https://helgeklein.com/blog/2008/09/why-disabling-the-creation-of-83-dos-file-names-will-not-improve-performance-or-will-it/)

[fsutil 8dot3name](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-8dot3name)


Prefix workaround
-----------------

Many WinAPIs support a long path workaround by prefixing the path with `\\?\`. This is only supported by a few tools and StaxRip uses it only for the most important features, more can be added by request.


Long path support in Windows 10
-------------------------------

Long path support is disabled by default in Windows 10, it can be enabled but will only work for tools that actually support it.

**StaxRip** supports long paths, but not all tools used by StaxRip support long paths.

**AviSynth** supports it since v3.6.2.  
https://github.com/AviSynth/AviSynthPlus/issues/187

**mkvtoolnix** supports it since v50.  
https://gitlab.com/mbunkus/mkvtoolnix/-/issues/2916

**x264** supports long paths since r3027.  
https://code.videolan.org/videolan/x264/-/issues/22

**avs2pipemod** supports long paths because it does not use any file IO APIs.

**fdkaac** supports long paths since v1.0.1.  
https://github.com/nu774/fdkaac/issues/42

**qaac** supports long paths since v2.71.  
https://github.com/nu774/qaac/issues/71

**MP4Box** supports long paths since v1.1.0 rev447.  
https://github.com/gpac/gpac/issues/1589


Requests and Status
-------------------

Below is a list of issue tracker requests we've made:

[x265](https://bitbucket.org/multicoreware/x265_git/issues/569/windows-10-long-path-support)  
Prefix workaround not working. DJATOM and Asuna builds support long path.

[nvenc](https://github.com/rigaya/NVEnc/issues/309)  
Prefix workaround not tested.

[vspipe](https://github.com/vapoursynth/vapoursynth/issues/629)  
Prefix workaround not working. Will be supported in r53. 

[ffmpeg](https://trac.ffmpeg.org/ticket/8885#ticket)  
Prefix workaround does work but staxrip implements it only for the most important ffmpeg features, more can be added on request.

[avsmeter](https://forum.doom9.org/showthread.php?p=1923853#post1923853)  
Prefix workaround not working.

[ffmsindex](https://github.com/FFMS/ffms2/issues/373)
Prefix workaround does work.

[eac3to](https://forum.doom9.org/showthread.php?p=1923907#post1923907)  
Prefix workaround does work but staxrip implements it only for the most important eac3to features, more can be added on request.


Code and Manifests
------------------

fdkaac  
https://github.com/nu774/fdkaac/blob/master/fdkaac.manifest

x264  
https://code.videolan.org/videolan/x264/-/blob/master/x264res.manifest

x265
https://github.com/DJATOM/x265-aMod/blob/aMod-3.4-new/source/x265res.manifest.in

StaxRip  
https://raw.githubusercontent.com/staxrip/staxrip/master/My%20Project/app.manifest

mkvtoolnix  
https://gitlab.com/mbunkus/mkvtoolnix/-/raw/main/src/extract/manifest.xml.erb

mpv  
https://raw.githubusercontent.com/mpv-player/mpv/master/osdep/mpv.exe.manifest

mpv.net  
https://raw.githubusercontent.com/stax76/mpv.net/master/mpv.net/app.manifest

mingw  
https://github.com/gpac/gpac/commit/af9bc874c710d3fa1e36c66ce006574d1cd0ac5f  
https://github.com/gpac/gpac/commit/39a078f7ff8e27b3dfec86b78f139258251c519b

Visual Studio C++ -> Project -> Properties -> Linker -> Manifest File

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
    <assemblyIdentity name="none" version="0.0.0.0"/>
    <application xmlns="urn:schemas-microsoft-com:asm.v3">
        <windowsSettings>
            <longPathAware xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">true</longPathAware>
        </windowsSettings>
    </application>
</assembly>
```

x264  
https://code.videolan.org/videolan/x264/-/merge_requests/37

mkvtoolnix  
https://gitlab.com/mbunkus/mkvtoolnix/-/commit/9cdae214ae5055aa2b0c218fccff96b862d3746f

fdkaac  
https://github.com/nu774/fdkaac/commit/ef17c9436ed5340f2e4370038cfcccba52ebc319
