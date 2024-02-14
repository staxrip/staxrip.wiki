Welcome to the StaxRip wiki!

You will find various information and documentation about StaxRip here.

If you are new to StaxRip or video encoding, you can get started with an [extensive beginner-friendly tutorial](https://staxrip.github.io/x265-encoding-tutorial).

[Most recent Wiki improvements](https://github.com/staxrip/staxrip/search?o=desc&q=&s=updated&type=wikis)


About
-----

StaxRip is a versatile video encoding GUI for Windows. It executes and controls console apps like x265, NVEnc, mkvmerge, ffmpeg, etc. and uses the scripting based frameservers, AviSynth+ and VapourSynth, for video processing.


Features
--------

- Support for a wide variety of formats and tools
- All popular and modern video encoders like x265 and NVEnc are supported
- Hardware encoding for AMD, Intel, and Nvidia
- Batch Processing
- Video editing using AviSynth+ and VapourSynth, direct control of the script and popular filters like QTGMC included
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


Installation
------------

It's important to understand that x64 and x86 can never be mixed. Everything StaxRip requires and everything it uses is x64. x86 plugins generally don't work in x64 applications.

- **Windows 7 x64** is the _minimum_ required Windows version. (*)
- **Windows 10 x64** is _RECOMMENDED_, and **necessary since version 2.5.0 if you want to use VapourSynth**. Still, you can use VapourSynth R52 with Python 3.8.x in StaxRip on Windows 7 if you _manually install_ them following [these instructions](https://github.com/staxrip/staxrip/wiki/How-to-use-VapourSynth-on-Windows-7-in-StaxRip-2.5.0-and-later). But user discretion is required in that case.
- A CPU supporting at least **AVX2** instruction set for some plugins to work: However, StaxRip can be _manually_ backwards-extended to **non-AVX2** processors with a workaround. See [this page](https://github.com/staxrip/staxrip/wiki/If-QTGMC-raises-errors-right-after-the-fresh-install...) in the Guides section.
- [.NET Framework](https://download.visualstudio.microsoft.com/download/pr/6f083c7e-bd40-44d4-9e3f-ffba71ec8b09/d05099507287c103a91bb68994498bde/ndp481-web.exe) is required in version 4.8.1
- [Visual C++ 2022 x64](https://download.visualstudio.microsoft.com/download/pr/f04bd1f4-d474-4dc1-bb63-5c059bb86c55/4DFE83C91124CD542F4222FE2C396CABEAC617BB6F59BDCBDF89FD6F0DF0A32F/VC_redist.x64.exe) with minimum version 14.30.30401.

(*) Please note, that MKVToolNix supports Windows 7 only until v64.0, so you have to downgrade yourself.

StaxRip is a _portable_ application, meaning that it has no installer. You only need to extract StaxRip's folder from the downloaded archive, using 7-zip or any archiver compatible with the 7-zip `7z` format. Once the folder is extracted, run the StaxRip.exe file.

StaxRip includes _portable_ versions of AviSynth+, VapourSynth, and Python. Therefore, installation of these tools is not required.

Hardware encoding works only on relatively recent hardware and up-to-date drivers.

It's not possible to start StaxRip from a location without full write access.


Setup
-----

First setup step is to select a proper scaling value for the User Interface:

- Main Window > Menu `Tools` > `Settings` > `User Interface`: set `Scale Factor`.

Default value is 1, but on FHD displays, some people prefer 1.15 or 1.20.

Also, in this same `Settings` menu, you are able to select a variety of dark themes for StaxRip.

Many other settings are available. However, please do not change any of them unless you are an advanced user.

Last but not least, don't forget to make sure that your Windows supports long file path: paths that are longer than 260 characters. See [this document](https://github.com/staxrip/staxrip/wiki/Windows-10-long-path-support) for more detail.


Documentation & useful links
----------------------

- You can find plenty of information and instructions on [Wiki](https://github.com/staxrip/staxrip/wiki).
- For the current changelog click here: [Changelog](https://github.com/staxrip/staxrip/blob/master/Changelog.md) - it's worth taking a look at it.
- To download StaxRip browse through all [Releases](https://github.com/staxrip/staxrip/releases) or jump directly to the [Latest Release](https://github.com/staxrip/staxrip/releases/latest).

Contribution / Support
----------------------

StaxRip is free to use under MIT license. If you want to contribute, you can report issues, open pull requests for bug fixes and extentions or you can donate.

##### **Donation**
If you want to donate for the huge amount of time and effort, you can do it by using those links:

- https://paypal.me/DendraspisViridis
- https://ko-fi.com/dendraspis
- https://www.buymeacoffee.com/dendraspis

Any contribution is highly appreciated! 

##### **Bug Reports / Feature Requests**
- Please try the latest [Release Version](https://github.com/staxrip/staxrip#download) first. Usually you will find that many outstanding bugs are already fixed in the latest release versions.
- You can also have a look at the [Changelog](https://github.com/staxrip/staxrip/blob/master/Changelog.md) to see if there is an entry already made for the bug/feature request you are experiencing/desiring.
- If the latest release version does not resolve your problem, please use the [Issue Tracker](https://github.com/staxrip/staxrip/issues). You need to be as precise as possible using the Issue Tracker template when opening a thread in it.

##### Community
- Feel free to join in the [StaxRip Community on Discord](https://discord.gg/uz8pVR79Bd), where you can chat and share knowledge with us and other StaxRip users. 
This is the way to go if you have questions regarding settings, usage, etc.
- Usage questions can also be asked on the *StaxRip threads* on
  - [Doom9](https://forum.doom9.org/showthread.php?t=172068)
  - [VideoHelp](https://forum.videohelp.com/threads/369913-StaxRip-support-thread)

  although no developer or contributor is active there anymore.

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

[Tool Update Requests](https://github.com/staxrip/staxrip/wiki/Tool-Update-Requests)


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

- [[About False Virus Detection Warnings]]
- [[How to use VapourSynth on Windows 7 in StaxRip 2.5.0 and later]]
- [[If QTGMC raises errors right after the fresh install...]]
- [[How to register DGDecNV(DGSource and DGIndexNV) in StaxRip]]
- [How to register DGTonemap & DGHDRtoSDR filters in StaxRip](https://github.com/staxrip/staxrip/wiki/How-to-register-DGTonemap-&-DGHDRtoSDR-filters-in-StaxRip)
- [[How to tonemap HDR to SDR]]
- [[Encoding Dynamic HDR10plus with StaxRip using x265, NVEncC, QSVEncC, VCEEncC]]
- [[Encoding Dolby Vision with StaxRip using x265, NVEncC, QSVEncC, VCEEncC]]
- [[Subtitles: how to hardcode them]]
- [[How to handle .ts and .m2ts files in StaxRip]]
- [[qsvenc bitrate modes]]
- [[x264 x265 Custom Quality Definitions]]
- [[How to edit a VFR(Variable Frame Rate) video avoiding audio sync issues in StaxRip]]
- [[Setting StaxRip to ignore Chapters automatically]]
- [[Intel OpenCL drivers could be required for some processors (Xeon, ...) to run some filters (KNLMeansCL, QTGMC, ...)]]
- [[How to set up a simple multithreaded QTGMC template for AviSynth]]
- [[VOB (DVD) Processing Tips]]
- [[x265 apparent performance drop FIX]]
- [German tutorial at encodingwissen.de](https://encodingwissen.de/praxis/staxrip)


Contributions
-------------

### Todo Wiki

Converting the [[Usage]] article from Restructured Text (reST) to Markdown, all other pages use Markdown.

Improving the [[Usage]] article.

Translating the [StaxRip tutorial at encodingwissen.de](https://encodingwissen.de/praxis/staxrip) from German to English using the deepl.com translator. The tutorial is licensed under Creative Commons:

https://creativecommons.org/licenses/by-nc-sa/3.0

https://encodingwissen.de/info

Generally improving the Wiki.

Wiki Docs: https://docs.github.com/en/github/building-a-strong-community/documenting-your-project-with-wikis

Wiki Docs Example: https://github.com/gpac/gpac/wiki


### Todo Website

Building a website with mobile support hosted on [GitHub pages](https://pages.github.com/).


### Development

VB.NET and the StaxRip codebase are suitable for learning how to program. VB.NET has an intuitive syntax, it's very similar to C#, only the syntax is different.


### Tool Maintenance and Releases

This is a boring but important task suitable for somebody learning to program.

### Linux and macOS port

This is an extremely ambitious goal but generally not impossibly using:

- C#
- Avalonia which is a mature and popular XAML based UI framework
- .NET Core also known as .NET 5

https://avaloniaui.net

https://github.com/AvaloniaUI/Avalonia
