# ImageProcessor

ImageProcessor.dll
==================
**ImageProcessor.dll** contains all the core functionality that allows for image manipulation via the `ImageFactory` class. This has a fluent API which allows you to easily chain methods to deliver the desired output. This library contains no web specific components so is suitable for both desktop and web applications.

```c#
// Read a file and resize it.
byte[] photoBytes = File.ReadAllBytes(file);
int quality = 70;
ImageFormat format = ImageFormat.Jpeg;
Size size = new Size(150, 0)

using (MemoryStream inStream = new MemoryStream(photoBytes))
{
    using (MemoryStream outStream = new MemoryStream())
    {
        using (ImageFactory imageFactory = new ImageFactory())
        {
            // Load, resize, set the format and quality and save an image.
            imageFactory.Load(inStream)
                        .Resize(size)
                        .Format(format)
                        .Quality(quality)
                        .Save(outStream);
        }

        // Do something with the stream.
    }
}
```

##Methods

Load
====

Loads the image to process. Always call this method first.

```c#
Load(MemoryStream memoryStream)
```

Parameters
* *memoryStream* 
  - The `System.IO.MemoryStream` containing the image information.

```c#
Load(string imagePath)
```

Parameters
* *imagePath* 
  - The absolute path to the image to load.

Reset
=====

Resets the current image to its original loaded state.

```c#
Reset()
```

Save
====

Saves the current image to the specified file path or MemoryStream.

```c#
Save(MemoryStream memoryStream)
```

Parameters
* *memoryStream* 
 - The `System.IO.MemoryStream` to save the image information to.
   
```c#
Save(string filePath)
```

Parameters
* *filePath* 
  - The absolute path to save the image to.

AddQueryString
==============

Adds a query-string to the image factory to allow auto-processing of remote files.

```c#
AddQueryString(string query)
```

Parameters
* *query* 
  - The query-string parameters to process.

Alpha
=====

Changes the opacity of the current image.

```c#
Alpha(int percentage)
```

Parameters
* *percentage* 
  - The percentage by which to alter the images opacity. Any integer between 0 and 100.

Brightness
==========

Changes the brightness of the current image.

```c#
Brightness(int percentage)
```

Parameters
* *percentage* 
  - The percentage by which to alter the images brightness. Any integer between -100 and 100.

Contrast
========

Changes the contrast of the current image.

```c#
Contrast(int percentage)
```

Parameters
* *percentage* 
  - The percentage by which to alter the images contrast. Any integer between -100 and 100.

Crop
====

Crops the current image to the given location and size.

```c#
Crop(Rectangle rectangle)
```

Parameters
* *rectangle* 
  - The `System.Drawing.Rectangle` containing the coordinates to crop the image to.

Filter
======

Applies a filter to the current image.

```c#
Filter(string filterName)
```

Parameters
* *filterName* 
  - The name of the filter to add to the image.
    
Available filters are:
* blackwhite
* comic
* lomograph
* greyscale
* polaroid
* sepia
* gotham
* hisatch
* losatch
* invert

Flip
====

Flips the current image either horizontally or vertically.

```c#
Flip(bool flipVertically)
```

Parameters
* *flipVertically* 
  - Whether to flip the image vertically.

Format
======

Sets the output format of the current image to the matching `System.Drawing.Imaging.ImageFormat`.

```c#
Format(ImageFormat imageFormat)
```

Parameters
* *imageFormat* 
  - The `System.Drawing.Imaging.ImageFormat` to set the image to.

Quality
======

Alters the output quality of the current image if the image is a jpeg.

```c#
Quality(int percentage)
```

Parameters
* *percentage* 
  - A value between 1 and 100 to set the quality to.