Stream inclusion can be controlled from the main window, or from the Container Options window.

For Audio Streams and Subtitles, you can set them to be automatically included or discarded in the options, and you can save these settings along with the Templates.

But for the CHAPTERS, the approach is different.

In StaxRip, **Chapters** will be extracted from the source file, and integrated to the target file by default:

![Example of chapters file appearing in the container options](https://user-images.githubusercontent.com/11800082/111967768-b948a380-8af8-11eb-8b33-4f3c74fd90ae.png)

So if you wish to discard automatically the chapters for any file of a certain type that is loaded into Staxrip, you must prevent the chapters from being extracted in the first place.

This is how you can do it:

![Discard Chapters automatically](https://user-images.githubusercontent.com/3157518/111989484-10d21980-8acf-11eb-96c0-9170a70d5e04.jpg)


1. Enter the menu Tools > Settings
2. Browse to Pre-processing
3. Select the handler that corresponds to the file type (extension) for which you want this to apply. In the example shown in the screenshot, the file type considered is mkv.
4. Click on Edit
5. Remove the tick from "Chapters Demuxing", Click on OK to close all the windows

As a result, chapters for this file type will no longer be extracted and used.

Thanks @JJkylee for the screenshots.
