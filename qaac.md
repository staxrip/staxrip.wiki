For AAC encoding qaac requires a non-free library from Apple, download:

https://secure-appldnld.apple.com/itunes12/001-50023-20201019-A1CA6082-1239-11EB-990E-FA5946985FC9/iTunes64Setup.exe

Also download makeportable2:

https://sites.google.com/site/qaacpage/cabinet/makeportable2.zip?attredirects=0&d=1

Put iTunes64Setup.exe and mekeportable2.cmd in the same folder and run mekeportable2.cmd,
a QTfiles64 folder is created that contains all the required libraries.

Put the QTfiles64 folder into the qaac folder or copy the files in
the StaxRip settings folder at:

Tools\Apple Application Support

If you put the files somewhere else use:

Main Menu > Apps > Manage > Apple Application Support > Tools > Edit Path

The following files are needed:

ASL.dll  
CoreAudioToolbox.dll  
CoreFoundation.dll  
icudt55.dll  
libdispatch.dll  
libicuin.dll  
libicuuc.dll  
objc.dll  

The MS VC runtime files are not needed because StaxRip has an All-In-One runtime
package included, it's located at:

Apps\Support\VC