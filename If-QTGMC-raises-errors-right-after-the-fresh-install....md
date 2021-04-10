If you run into these errors when you try to apply `QTGMC` in StaxRip right out of the box,

![QTGMC errors](https://user-images.githubusercontent.com/7032941/114224279-438d6600-9947-11eb-8199-0f0781afca79.jpg)

it is highly probable that your CPU does not support `AVX`.

In that case, you need to replace the original `plugins_JPSDR.dll` in `<StaxRip-Folder>\Apps\Plugins\AVS\JPSDR\` with a no-`AVX` version as follows.

1. Download `plugins_JPSDR_vX_X_X.7z` from [here](https://github.com/jpsdr/plugins_JPSDR/releases).

2. Unzip it and replace the original `plugins_JPSDR.dll` in `<StaxRip-Folder>\Apps\Plugins\AVS\JPSDR\` with the one in `plugins_JPSDR_vX_X_X\x64\Release_clang_W7\`.

3. Update `JPSDR` version info in `Apps Manager(F9)`: `<JPSDR-version-number> Clang W7`.

For more info, see [this issue thread](https://github.com/staxrip/staxrip/issues/654).
