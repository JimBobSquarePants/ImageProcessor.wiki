## Common `using` statements

```csharp
using ImageProcessor;
using ImageProcessor.Imaging.Formats;
using System.Drawing;
using System.IO;
```

## Resize example

```csharp
// Read a file and resize it.
byte[] source = File.ReadAllBytes(file);
 
using (MemoryStream inStream = new MemoryStream(source))
using (MemoryStream outStream = new MemoryStream())
using (ImageFactory imageFactory = new ImageFactory())
{
    // Load, resize, set the format, and quality and save an image.
    imageFactory.Load(inStream)
                .Resize(new Size(144, 144))
                .Format(new PngFormat())
                .Quality(70)
                .Save(outStream);

    // Use the outStream.
    // E.g. byte[] resizedImage = outStream.ToArray();
} 
```