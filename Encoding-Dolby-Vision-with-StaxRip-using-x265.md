Dolby Vision video streams can sometimes use dynamic metadata, which you will need to extract from the source video prior to encoding.
This data must be extracted to a file known as the **RPU** file, using dovi_tool by Quietvoid.
Get dovi_tool and its documentation [here](https://github.com/quietvoid/dovi_tool).

Basically, the syntax is:
- `dovi_tool extract-rpu video.hevc`

This will extract the RPU data from your source `.hevc` stream to a file called `RPU.bin`

Once you get this file, drop the source video in StaxRip, then open x265 encoder options and go to the section `Bitstream` where you will find the setting for `Dolby Vision Profile`, and the entry `Dolby Vision RPU` which allows you to browse to the newly extracted file `RPU.bin`, as shown below:

![Image showing where to set the Dolby Vision dynamic metadata file](https://i.imgur.com/o995bMz.png)

Once you have browsed to the file `RPU.bin`, and set the correct value of `Dolby Vision Profile`, validate and begin your encoding.