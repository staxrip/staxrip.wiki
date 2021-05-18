Dolby Vision is a _proprietary_ HDR format, and thus only limited information is released to the public. Therefore, you need to be aware that dealing with Dolby Vision format using _open source_ tools can be limited because of its property.

Dolby Vision has two major types of profiles: single-layer profiles and dual-layer profiles.

Most popular single-layer profiles are 5(Dolby Vision only), 8.1(HDR10 compatible) and 8.2(SDR compatible).

![](https://avdisco.com/uploads/default/original/1X/34572c0b9749856ee22c4a19032f55dc72e2604e.png)

Profile 7 is a typical dual-layer profile that is used in Dolby Vision 4K UHD Blu-ray content. It is composed of a _base layer_ (BL, usually UHD), and an _enhancement layer_ (EL, FHD). Dealing with profile 7 content using open source software is tricky and sometimes challenging. Since `x265` can encode only to profiles 5, 8.1, and 8.2, we will focus on these single-layer profiles.

Dolby Vision video streams use dynamic metadata, a metadata 'stream' that depends on scenes and frames. You need to extract the dynamic metadata embedded in the source video stream prior to encoding. This data can be extracted to a file known as the RPU(Reference Processing Unit) file using `dovi_tool` by Quietvoid. Get `dovi_tool` and its documentation [here](https://github.com/quietvoid/dovi_tool).

Basically, the syntax is:

```
dovi_tool extract-rpu video.hevc
```

If you want to pipe the source file via `ffmpeg`, the command line will be like:

```
ffmpeg.exe -hide_banner -i INPUT -bsf:v hevc_mp4toannexb -c:v copy -f hevc - | dovi_tool extract-rpu -
```

where `INPUT` needs to be altered according to the source file name.

This will extract the RPU data from your source `hevc` stream to a file called `RPU.bin`.

After you get this file, drop the source video in StaxRip, then open `x265` encoder options and go to the section `Bitstream` where you will find the setting for `Dolby Vision Profile` and the entry `Dolby Vision RPU` which allows you to browse to the newly extracted file `RPU.bin`, as shown below:

▼ Profile 5 `x265` settings example
![](https://i.imgur.com/gPknBZq.png)

▼ Profile 8.1 `x265` settings example
![](https://i.imgur.com/a6rb9Gx.png)

Once you correctly set the path to the file `RPU.bin` and set the correct value of `Dolby Vision Profile`, validate and begin your encoding.


### Side notes

1. `LSMASHVideoSource` (20210423 HolyWu) seems to have an issue with opening the Dolby Vision hevc streams (both Profile 5 and Profile 8.1): the frame rate (or playback duration) is totally wrong. It seems that the problem is due to L-SMASH itself (upstream issue). See [here](https://github.com/HolyWu/L-SMASH-Works/issues/21) for detail. Therefore, use another source filter like `FFVideoSource` or `LWLibavVideoSource`.

2. Do _not_ enable _chunk encoding_. Since the dynamic metadata (RPU) is dependent on scenes/frames, splitting only frames by enabling chunk encoding is definitely not going to work well.

3. Profile 5 is playable on _only_ Dolby Vision enabled devices. So it cannot be played properly on open source players like mpv, mpc, etc. The tonemapping is really weird if the Dolby Vision dynamic metadata is not properly parsed and applied by the player. This is true even if you force-put HDR10-like metadata (SMPTE 2086) in the video stream by re-encoding or if you [tonemap the Profile 5 source video down to SDR following the standard methods](https://github.com/staxrip/staxrip/wiki/How-to-tonemap-HDR-to-SDR).


### ★★★ BIG **_CATCH_** ★★★

1. You need to either

- _**remux**_ the output `mkv` or `mp4` to `ts`

or

- _manually_ mux the output `hevc` video stream in the `temp` folder with audio files

using [`tsMuxeR`](https://github.com/justdan96/tsMuxer/releases) (nightly portable), in order to preserve the Dolby Vision info in the video stream mediainfo metadata.

Currently, other muxers like `mkvmerge`, `MP4Box`, or `ffmpeg` do not seem to be able to show Dolby Vision info in the video stream mediainfo metadata.


2. `MP4Box` shows the Dolby Vision info in the video stream mediainfo metadata _only when the video stream is copied from the source_. It doesn't work for re-encoded video streams. For more detailed explanation on the intricacies of muxing Dolby Vision video streams, see [this post in Doom9's forum](https://forum.doom9.org/showthread.php?p=1942518#post1942518).


▼ Muxing Dolby Vision `hevc` with audio in `tsMuxeR GUI` nightly build
![](https://i.imgur.com/G1GDGxU.png)

▼ Dolby Vision info preserved in the `ts` file muxed via `tsMuxeR GUI` nightly build
![](https://i.imgur.com/2lJXMIh.png)


### External Informative Links
- https://codecalamity.com/encoding-uhd-4k-hdr10-videos-with-ffmpeg/
- https://avdisco.com/t/demystifying-dolby-vision-profile-levels-dolby-vision-levels-mel-fel/95
