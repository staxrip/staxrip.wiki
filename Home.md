Welcome to the staxrip wiki!

You will find here various information and documentation about StaxRip.


About
-----

StaxRip is a video encoding GUI for Windows, it executes and controls
console apps like x265, NVEnc, mkvmerge and ffmpeg and uses the scripting
based frameservers AviSynth and VapourSynth for video processing.


Features
--------

- Support for a wide variety of formats and tools
- All popular and modern video encoders like x265 and nvenc are supported
- Hardware encoding for AMD, Intel and NVIDIA
- Batch Processing
- Video editing using AviSynth and VapourSynth, direct control of the script and popular filters like QTGMC included
- Scriptable via PowerShell
- Minimal user interaction required due to rich configuration and automation features
- Copy modes for audio and video for plain remuxing
- Cut/Trim feature, for MKV output no re-encoding is required
- High DPI scaling
- Dark Mode, Themes
- Portable, nothing has to be installed
- Parallel Job processing, parallel audio video processing, parallel chunk encoding for x265 and aomenc

[[Full list of features]]


Screenshots
-----------

[[Screenshots]]


Download
--------

[Download](https://github.com/staxrip/staxrip#download)


Installation
------------

It's important to understand that x64 and x86 can never be mixed, everything StaxRip requires and everything it uses is x64, x86 plugins generally don't work in x64 applications.

Windows 7 x64 is the minimum required Windows version.

[.NET Framework](https://www.microsoft.com/net/download/dotnet-framework-runtime) is required in version 4.8.

Another requirement is [Visual C++ 2019 x64](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads) with minimum version 14.25.28508.

StaxRip has portable versions of AviSynth, VapourSynth and Python included, a setup is not required.

Hardware encoding works only on newer hardware and up to date drivers.

It's not possible to start StaxRip from a location without full write access.


Setup
-----

First setup step is to select a proper scaling value for the User Interface:

- Main Window > Menu Tools > Settings > User Interface: set "Scale factor".

Default value is 1, but on FHD displays, some people prefer 1.15 or 1.20.

Also, in this same settings menu, you are able to select a dark theme for StaxRip.

Many other settings are available, please do not change any of them unless you are an advanced user.


Support
-------

For bug reports and feature requests please use the [Issue Tracker](https://github.com/staxrip/staxrip/issues).

Before making a bug report please try the newest [Beta Version](https://github.com/staxrip/staxrip#download) first.

Usage questions can be asked on the [StaxRip thread](https://forum.videohelp.com/threads/369913-StaxRip-support-thread) of the VideoHelp forum.

#### User Chat

https://discord.gg/rRn7vGU


Usage
-----

[[Usage]]


Tools
-----

#### Tool Documentation

- [[x264]]
- [[x265]]
- [[ffmpeg]]
- [[aomenc]]
- [[qaac]]

[Full list of supported tools](https://github.com/staxrip/staxrip/wiki/Tools)

[Tool-Update-Requests](https://github.com/staxrip/staxrip/wiki/Tool-Update-Requests)

Power User
----------

- [[Full list of features]]
- [[Command Line Interface]]
- [[Commands]]
- [[Macros]]
- [[PowerShell Scripting]]
- [[AviSynth Unicode support on Windows 10 1903]]
- [[Windows 10 long path support]]


Frequently Asked Questions
--------------------------

[[Frequently Asked Questions]]


Guides
------

- [[How to register DGDecNV(DGSource and DGIndexNV) in StaxRip]]
- [How to register DGTonemap & DGHDRtoSDR filters in StaxRip](How-to-register-DGTonemap-&-DGHDRtoSDR-filters-in-StaxRip)
- [[Subtitles: how to hardcode them]]
- [[qsvenc bitrate modes]]
- [[x264 x265 Custom Quality Definitions]]
- [[Intel OpenCL drivers could be required for some processors (Xeon, ...) to run some filters (KNLMeansCL, QTGMC, ...)]]
- [[x265 apparent performance drop FIX]]

Todo
----

[[Usage]] article needs to be converted from rest to markdown.

[[x264 x265 Customized Progress Text Tweaks]] needs to be revised because the feature is no longer needed, Patman builds now have native support.