HDR10+ video stream employs dynamic metadata.
In order to re-encode HDR10+ streams in StaxRip, this dynamic metadata is required.
You have two solutions in StaxRip:

1. Using x265, requires prior extraction of the dynamic metadata `.json` file
2. Using NVEnc, you can copy directly the dynamic metadata content and requires no prior operation

## Using x265

Prior to encoding in Staxrip, you need to extract the dynamic metadata file, using the CLI tool **hdr10plus_parser** by Quietvoid.
You can get this tool and read its documentation [here](https://github.com/quietvoid/hdr10plus_parser).
Basically, the syntax is:
- `hdr10plus_parser.exe "path/to/source.hevc" -o metadata.json`

This will extract the dynamic metadata content from your source `.hevc` stream to the file `metadata.json` file.

Once you have that file, you can drop your source video in StaxRip, open the x265 encoder's options, then inside the VUI section, you'll find the entry for `HDR10 Info File`. There you browse to your newly extracted file `metadata.json`.

![Image showing where to locate HDR10+ Info File in StaxRip](https://user-images.githubusercontent.com/17828567/117060820-12c40500-ad2a-11eb-8713-c506a57ad51e.jpg)

Validate the options, and you're ready to encode.

## Using NVEnc

NVEnc includes a feature to directly use dynamic metadata from the source, so there is no need to extract that data.
Very simply, in the NVEnc.H265 VUI section, at the `HDR10 Info File` entry, instead of browsing to any file, type-in the word `copy` as shown below.

![How to use copy in HDR10 Info File, in the NVENC options](https://user-images.githubusercontent.com/3157518/116915945-89b1ae80-ac01-11eb-86f1-5a72a3be584d.png)

This will indicate to NVEnc to use directly dynamic metadata from the source video stream.

Validate the options, and you're ready to encode.



