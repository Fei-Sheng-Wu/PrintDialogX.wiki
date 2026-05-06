### Tabular Data Presentation

> A sample demonstration of efficient visualization of paginated tabular data using a custom, specialized `FrameworkElement` to perform the rendering in a lazy-loading manner. Support titles, footers, multi-row headers, and dynamic page layouts, with extensive flexibility for customization.

#### Using Directives

```c#
using System;
using System.Linq;
using System.Globalization;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Media;
using System.Windows.Threading;
```

#### Demonstration

```c#
private static readonly IEnumerable<object> TEST_HEADER = ["Header 1", "Header 2", "Header 3", "Header 4", "Header 5", "Header 6"];
private static readonly IEnumerable<object> TEST_DATA = ["Text 1", "Text 2", 3, "Text 4", 5.00, 6000];
```
```c#
double captionHeight = 32;
string captionText = "Data Report";
Typeface captionFontFamily = new("Arial");
double captionFontSize = 24;
Brush captionFontColor = Brushes.Black;

double subcaptionHeight = 28;
string subcaptionText = "Generated at {TIME}";
Typeface subcaptionFontFamily = new("Arial");
double subcaptionFontSize = 12;
Brush subcaptionFontColor = Brushes.Gray;

double footerHeight = 28;
string footerText = "Page {PAGE_CURRENT} / {PAGE_COUNT} with {ROW_COUNT} rows";
Typeface footerFontFamily = new("Arial");
double footerFontSize = 12;
Brush footerFontColor = Brushes.Black;

PrintDialogX.PrintDialog dialog = new();
dialog.ShowDialog(async () =>
{
    // Retrieve the data information, where multi-row headers are supported.
    // @TODO: Replace the testing data with the actual data.
    // ...

    double[] columnWidths = [0.2, 0.4, 0.1, 0.1, 0.1, 0.1];

    IEnumerable<object>[] headers = [[.. TEST_HEADER]];
    double headerHeight = 32;
    Brush[] headerFills = [Brushes.LightGray];
    Pen[] headerBorders = [new(Brushes.Black, 1)];
    double headerPadding = 4;
    Typeface headerFontFamily = new("Arial");
    double headerFontSize = 12;
    Brush headerFontColor = Brushes.Black;

    IEnumerable<IEnumerable<object>> data = Enumerable.Repeat(TEST_DATA, 300000);
    double dataHeight = 24;
    Brush[] dataFills = [Brushes.White, Brushes.WhiteSmoke];
    Pen[] dataBorders = [new(Brushes.Black, 1)];
    double dataPadding = 4;
    Typeface dataFontFamily = new("Arial");
    double dataFontSize = 12;
    Brush dataFontColor = Brushes.Black;

    // Allow for other UI updates.
    await Dispatcher.Yield();

    // Create an empty document upon starting, and only create the pages when the measured size is available.
    PrintDialogX.PrintDocument document = new();
    document.PrintSettingsChanged += async (sender, e) =>
    {
        if (document.MeasuredSize == Size.Empty)
        {
            return;
        }

        e.IsUpdating = null;

        // Construct the shared instances of the page-dependent renderer.
        int page = 1;
        DateTime time = DateTime.Now;
        string textFormatter(string text, TabularPresenterInformation information)
        {
            text = text.Replace("{TIME}", time.ToString(CultureInfo.InvariantCulture));
            text = text.Replace("{PAGE_CURRENT}", information.Page.ToString(CultureInfo.InvariantCulture));
            text = text.Replace("{PAGE_COUNT}", (page - 1).ToString(CultureInfo.InvariantCulture));
            text = text.Replace("{ROW_COUNT}", information.Capacity.ToString(CultureInfo.InvariantCulture));

            return text;
        }
        (double Height, TabularPresenterRenderer Renderer) titleRenderer(TabularPresenterInformation information)
        {
            return (captionHeight + subcaptionHeight, context =>
            {
                // Render the caption.
                TabularPresenter.DrawValue(context.DrawingContext, textFormatter(captionText, information), new(0, 0, document.MeasuredSize.Width, captionHeight), null, captionFontFamily, captionFontSize, captionFontColor, text =>
                {
                    text.TextAlignment = TextAlignment.Center;
                });
                // Render the subcaption.
                TabularPresenter.DrawValue(context.DrawingContext, textFormatter(subcaptionText, information), new(0, captionHeight, document.MeasuredSize.Width, subcaptionHeight), null, subcaptionFontFamily, subcaptionFontSize, subcaptionFontColor, text =>
                {
                    text.TextAlignment = TextAlignment.Center;
                });

                return context.RowPosition + new Vector(0, captionHeight + subcaptionHeight);
            });
        }
        (double Height, TabularPresenterRenderer Renderer) footerRenderer(TabularPresenterInformation information)
        {
            return (footerHeight, context =>
            {
                // Render the footer.
                TabularPresenter.DrawValue(context.DrawingContext, textFormatter(footerText, information), new(0, document.MeasuredSize.Height - footerHeight, document.MeasuredSize.Width, footerHeight), null, footerFontFamily, footerFontSize, footerFontColor, text =>
                {
                    text.TextAlignment = TextAlignment.Center;
                });

                return context.RowPosition + new Vector(0, footerHeight);
            });
        }

        // Construct the shared instances of the page-independent renderers.
        double[] widths = [.. columnWidths.Select(x => x * document.MeasuredSize.Width)];
        Point headerRenderer(TabularPresenterRendererContext context)
        {
            // Render the header row.
            return TabularPresenter.RenderRow(context, widths, headerHeight, headerFills, headerBorders, null, (c, x, y, i) => TabularPresenter.DrawValue(c, x, y, headerPadding, headerFontFamily, headerFontSize, headerFontColor, text =>
            {
                text.TextAlignment = TextAlignment.Center;
            }));
        }
        Point dataRenderer(TabularPresenterRendererContext context)
        {
            // Render the data row.
            return TabularPresenter.RenderRow(context, widths, dataHeight, dataFills, dataBorders, null, (c, x, y, i) => TabularPresenter.DrawValue(c, x, y, dataPadding, dataFontFamily, dataFontSize, dataFontColor));
        }

        using IEnumerator<IEnumerable<object>> enumerator = data.GetEnumerator();
        while (enumerator.MoveNext())
        {
            // Format the page based on the page number.
            TabularPresenterInformation information = new(page, 0);
            (double Height, TabularPresenterRenderer Renderer)? title = null;
            (double Height, TabularPresenterRenderer Renderer)? footer = null;
            switch (page)
            {
                //// For example:
                //case > 1:
                //    // Render the title only on the first page.
                //    title = null;
                //    footer = footerRenderer(information);
                //    break;
                default:
                    // Render everything by default.
                    title = titleRenderer(information);
                    footer = footerRenderer(information);
                    break;
            }

            // Compute the capacity for the current page.
            int capacity = Math.Max(1, (int)((document.MeasuredSize.Height - (title?.Height ?? 0) - headerHeight * headers.Length - (footer?.Height ?? 0)) / dataHeight));

            // Attain the data for the current page.
            List<IEnumerable<object>> chunk = new(capacity);
            for (int i = 0; i < capacity; i++)
            {
                chunk.Add(enumerator.Current);
                information.Capacity++;

                if (!enumerator.MoveNext())
                {
                    break;
                }
            }

            // Construct the data presenter for the current page.
            document.Pages.Add(new()
            {
                Content = new TabularPresenter()
                {
                    TitleRenderer = title?.Renderer,
                    Headers = headers,
                    HeaderRenderer = headerRenderer,
                    Data = chunk,
                    DataRenderer = dataRenderer,
                    FooterRenderer = footer?.Renderer
                }
            });
            page++;

            await Dispatcher.Yield();
        }

        e.IsUpdating = true;
    };

    dialog.Document = document;
});
```

#### `TabularPresenterInformation` Implementation

```c#
public class TabularPresenterInformation(int page, int capacity)
{
    public int Page { get; set; } = page;
    public int Capacity { get; set; } = capacity;
}
```

#### `TabularPresenter` Implementation

```c#
public delegate Point TabularPresenterRenderer(TabularPresenterRendererContext context);
public record TabularPresenterRendererContext(DrawingContext DrawingContext, Size PresenterSize, IEnumerable<object>? Row, int RowIndex, Point RowPosition);

public class TabularPresenter : FrameworkElement
{
    public TabularPresenterRenderer? TitleRenderer { get; set; } = null;

    public IEnumerable<IEnumerable<object>>? Headers { get; set; } = null;
    public TabularPresenterRenderer? HeaderRenderer { get; set; } = x => RenderRow(x, null, null, [Brushes.LightGray]);

    public IEnumerable<IEnumerable<object>>? Data { get; set; } = null;
    public TabularPresenterRenderer? DataRenderer { get; set; } = x => RenderRow(x, null, null, [Brushes.Transparent, Brushes.WhiteSmoke]);

    public TabularPresenterRenderer? FooterRenderer { get; set; } = null;

    private static readonly (double Height, Brush Fill, Pen Border, Typeface FontFamily, double FontSize, Brush FontColor) DEFAULTS = (24, Brushes.Transparent, new(Brushes.Black, 1), new("Arial"), 16, Brushes.Black);

    protected override void OnRender(DrawingContext context)
    {
        // Render the title.
        Point position = TitleRenderer?.Invoke(new(context, RenderSize, null, 0, new())) ?? new();

        // Render the headers.
        int index = 0;
        foreach (IEnumerable<object> row in Headers ?? [])
        {
            position = HeaderRenderer?.Invoke(new(context, RenderSize, row, index, position)) ?? position;
            index++;
        }

        // Render the data.
        index = 0;
        foreach (IEnumerable<object> row in Data ?? [])
        {
            position = DataRenderer?.Invoke(new(context, RenderSize, row, index, position)) ?? position;
            index++;
        }

        // Render the footer.
        FooterRenderer?.Invoke(new(context, RenderSize, null, 0, position));
    }

    public static Point RenderRow(TabularPresenterRendererContext context, double[]? widths = null, double? height = null, Brush[]? fills = null, Pen[]? borders = null, Action<DrawingContext, Brush, Pen, Rect, int>? backgrounder = null, Action<DrawingContext, object, Rect, int>? valuer = null)
    {
        backgrounder ??= (c, x, y, z, i) => DrawBackground(c, x, y, z);
        valuer ??= (c, x, y, i) => DrawValue(c, x, y);

        int index = 0;
        double x = context.RowPosition.X;
        double partition = widths == null && context.Row != null ? context.PresenterSize.Width / context.Row.Count() : 0;
        foreach (object cell in context.Row ?? [])
        {
            // Fallback to the defaults if nothing is specified.
            double width = widths != null ? widths[index % widths.Length] : partition;
            Brush fill = fills != null ? fills[context.RowIndex % fills.Length] : DEFAULTS.Fill;
            Pen border = borders != null ? borders[context.RowIndex % borders.Length] : DEFAULTS.Border;

            // Render the cell container and the cell value.
            Rect bound = new(x, context.RowPosition.Y, width, height ?? DEFAULTS.Height);
            backgrounder(context.DrawingContext, fill, border, bound, index);
            valuer(context.DrawingContext, cell, bound, index);

            index++;
            x += width;
        }

        return context.RowPosition + new Vector(0, height ?? DEFAULTS.Height);
    }

    public static void DrawBackground(DrawingContext context, Brush fill, Pen border, Rect bound)
    {
        context.DrawRectangle(fill, border, bound);
    }

    public static void DrawValue(DrawingContext context, object value, Rect bound, double? padding = null, Typeface? typeface = null, double? size = null, Brush? color = null, Action<FormattedText>? callback = null, double ppd = 3.125)
    {
        // @TODO: Convert the value to its string representation based on its type.
        (string? representation, TextAlignment alignment) = value switch
        {
            string text => (text, TextAlignment.Left),
            sbyte or byte or short or ushort or int or uint or long or ulong or float or double or decimal => (Convert.ToString(value, CultureInfo.InvariantCulture), TextAlignment.Right),
            //// For example:
            //DateTime date => (date.ToString("d", CultureInfo.InvariantCulture), TextAlignment.Center),
            _ => (Convert.ToString(value, CultureInfo.InvariantCulture), TextAlignment.Left)
        };

        // Format the value using a consistent pixels per DIP for printing.
        FormattedText formatted = new(representation ?? string.Empty, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, typeface ?? DEFAULTS.FontFamily, size ?? DEFAULTS.FontSize, color ?? DEFAULTS.FontColor, ppd)
        {
            MaxTextWidth = bound.Width - (padding ?? 0) * 2,
            MaxTextHeight = bound.Height,
            TextAlignment = alignment
        };
        callback?.Invoke(formatted);

        // Center the text vertically.
        context.DrawText(formatted, new(bound.X + (padding ?? 0), bound.Y + bound.Height / 2 - formatted.Height / 2));
    }
}
```