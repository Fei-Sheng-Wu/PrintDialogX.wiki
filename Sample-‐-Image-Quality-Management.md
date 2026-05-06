### Image Quality Management

> A sample demonstration of custom control over the quality of images by setting the bitmap scaling mode of the relevant elements.

#### Using Directives

```c#
using System;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Controls;
```

#### Demonstration

```c#
PrintDialogX.PrintDocument document = new();
PrintDialogX.PrintPage page = new();
document.Pages.Add(page);

StackPanel panel = new()
{
    Orientation = Orientation.Vertical
};
page.Content = panel;

// Construct the bitmap for the images.
int width = 32;
int height = 8;
WriteableBitmap bitmap = new(width, height, 96, 96, PixelFormats.Bgr32, null);
int[] origins = new int[width * height * 4];
for (int y = 0; y < height; y++)
{
    for (int x = 0, i = y * width * 4; x < width; x++, i += 4)
    {
        origins[i] = x;
        origins[i + 1] = y;
        origins[i + 2] = x + y;
    }
}
byte[] pixels = [.. origins.Select(x => (byte)((Math.Sin(x * 0.4) * 0.5 + 0.5) * 255.0))];
bitmap.WritePixels(new(0, 0, width, height), pixels, width * 4, 0);
bitmap.Freeze();

// Create an image with nearest-neighbor scaling.
Image imageNearest = new()
{
    Source = bitmap
};
RenderOptions.SetBitmapScalingMode(imageNearest, BitmapScalingMode.NearestNeighbor);
panel.Children.Add(imageNearest);

// Create an image with linear scaling.
Image imageLinear = new()
{
    Margin = new(0, 8, 0, 0),
    Source = bitmap
};
RenderOptions.SetBitmapScalingMode(imageLinear, BitmapScalingMode.Linear);
panel.Children.Add(imageLinear);

// Create an image with Fant scaling.
Image imageFant = new()
{
    Margin = new(0, 8, 0, 0),
    Source = bitmap
};
RenderOptions.SetBitmapScalingMode(imageFant, BitmapScalingMode.Fant);
panel.Children.Add(imageFant);

PrintDialogX.PrintDialog dialog = new()
{
    Document = document
};
dialog.ShowDialog();
```