If you run into this error after updating/installing ImageMagick on OSX:
```
Dyld Error Message:
  Library not loaded: /usr/local/lib/liblzma.5.dylib
  Referenced from: /usr/local/bin/identify
  Reason: image not found
```
### Follow these steps:

1. Remove ImageMagick:
```
brew remove --purge imagemagick
```

2. Install optional dependencies for ImageMagick:
```
brew install fontconfig libtiff little-cms2 jasper libwmf librsvg liblqr openexr ghostscript webp
```

3. Re-install ImageMagick
```
brew install imagemagick
```