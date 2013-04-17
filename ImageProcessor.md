# ImageProcessor

ImageProcessor.dll
==================
**ImageProcessor.dll** contains all the core functionality that allows for image manipulation via the `ImageFactory` class. This has a fluent API which allows you to easily chain methods to deliver the desired output. This library contains no web specific components so is suitable for both desktop and web applications.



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

Methods
=======

### Load

Loads the image to process. Always call this method first.

**Load(MemoryStream memoryStream)**

Parameters
* *memoryStream* 
  - The `System.IO.MemoryStream` containing the image information.


**Load(string imagePath)**

Parameters
* *imagePath* 
  - The absolute path to the image to load.