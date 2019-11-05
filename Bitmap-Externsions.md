We provide extension methods via a separate project [NumSharp.Bitmap](https://www.nuget.org/packages/NumSharp.Bitmap/).

```C#
//install nuget package
PM> Install-Package NumSharp.Bitmap
using NumSharp;

NDArray nd = bitmap.ToNDArray(flat: false, copy: true, discardAlpha: true);
Bitmap bmp = nd.ToBitmap();
Assert.IsTrue(bmp content equals to original bitmap without alpha unless there was none in the first place);
```
The source is a 300-lines file, ([see more](https://github.com/SciSharp/NumSharp/blob/master/src/NumSharp.Bitmap/np_.extensions.cs)) and provides various extensions and overloads such as support for `BitmapData` (via `AsNDArray`) and conversion backwards to `Bitmap` (via `ToBitmap`).
