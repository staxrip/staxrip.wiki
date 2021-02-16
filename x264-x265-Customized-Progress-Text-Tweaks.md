2.1.7.6 Beta introduced a new feature: _x264_ and _x265_ can be enabled to have shorter customized progress texts. This feature saves a lot of space in the progress bar if activated, and it goes well with the shipped x264/x265 mod builds by @DJATOM.

You can enable this feature in `Tools` > `Settings` > `User Interface` as follows:
(It's enabled by default starting with 2.1.7.8.)

![x264/x265 customized progress text setting](https://i.imgur.com/nCpIrIS.jpg)


### [x264]

The default customized progress text is as follows:

![x264 default customized progress text](https://i.imgur.com/qyYX4JF.jpg)

As you can see, the progress text is shortened drastically. But since @DJATOM's x264 build provides a progress header as well, it remains apart from the progress text.

In order to remove this header, you need to add a (custom) x264 option `--no-progress-header` as follows:

**<2.1.7.6>**

![x264 custom option --no-progress-header](https://i.imgur.com/lpmRxdC.jpg)

**<2.1.7.7 and above>**

_Show progress header_ is incorporated as an x264 option in 2.1.7.7, so you just need to uncheck it.

![x264 option --no-progress-header](https://i.imgur.com/vaUq41p.jpg)

This option removes the header as follows:

![Tweaked x264 customized progress text](https://i.imgur.com/Hzer7e7.jpg)


### [x265]

The default customized progress text is as follows:

![x265 default customized progress text](https://i.imgur.com/ZF85jgP.jpg)

But @DJATOM provides a custom option that enables users to monitor how many frames are passed from the script to x265.
You can enable it by adding this custom option `--progress-readframes` as follows:

![x265 custom option --progress-readframes](https://i.imgur.com/07yl8ia.jpg)

**<2.1.8.1 and above>**

In 2.1.8.1, _Progress Readframes_ option is incorporated for @DJATOM's x265 build.

![x265 --progress-readframes](https://i.imgur.com/ZUyI5b8.jpg)


This option provides additional information in the progress text as follows:

![Tweaked x265 customized progress text](https://i.imgur.com/jmonFHQ.jpg)
