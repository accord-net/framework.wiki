The framework comes with a collection dataset classes that can be used to retrieve popular datasets or data collections from the web into your development machine. 

# Test Images

The TestImages class can be used to retrieve common image processing test images, such as [Lena Söderberg's picture](https://en.wikipedia.org/wiki/Lenna):

```csharp
var ds = new TestImages();
Bitmap lena = ds["lena.bmp"];
```

# Free Spoken Digits Dataset

The FreeSpokenDigitsDataset class can be used to retrieve audio samples from the [Free Spoken Digits Dataset project](https://github.com/Jakobovski/free-spoken-digit-dataset).

```csharp
```
