# Code:

```csharp
/*
 * Test program for class GraphicsWindow.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Show the Graphics Window
            if (GraphicsWindow.Show())
            {
                TextWindow.WriteLine("Graphics window initialized successfully.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to show graphics window: {GraphicsWindow.LastError}");
                return;
            }

            // Set the window dimensions
            GraphicsWindow.Width = 500;
            GraphicsWindow.Height = 400;

            // Set background color
            GraphicsWindow.BackgroundColor = "LightBlue";
            TextWindow.WriteLine("Background color set to LightBlue.");

            // Set pen color and pen width
            GraphicsWindow.PenColor = "Black";
            GraphicsWindow.PenWidth = 5;
            TextWindow.WriteLine("Pen color set to Black and pen width to 5.");

            // Set brush color
            GraphicsWindow.BrushColor = "Yellow";
            TextWindow.WriteLine("Brush color set to Yellow.");

            // Draw a rectangle
            if (GraphicsWindow.DrawRectangle(50, 50, 150, 100))
            {
                TextWindow.WriteLine("Rectangle drawn at (50, 50) with width 150 and height 100.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to draw rectangle: {GraphicsWindow.LastError}");
            }

            // Fill a rectangle
            if (GraphicsWindow.FillRectangle(250, 50, 150, 100))
            {
                TextWindow.WriteLine("Filled rectangle at (250, 50) with width 150 and height 100.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to fill rectangle: {GraphicsWindow.LastError}");
            }

            // Draw and fill an ellipse
            if (GraphicsWindow.DrawEllipse(100, 200, 120, 80))
            {
                TextWindow.WriteLine("Ellipse drawn at (100, 200) with width 120 and height 80.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to draw ellipse: {GraphicsWindow.LastError}");
            }

            if (GraphicsWindow.FillEllipse(300, 200, 120, 80))
            {
                TextWindow.WriteLine("Filled ellipse at (300, 200) with width 120 and height 80.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to fill ellipse: {GraphicsWindow.LastError}");
            }

            // Draw text on the window
            GraphicsWindow.FontName = "Arial";
            GraphicsWindow.FontSize = 16;
            if (GraphicsWindow.DrawText(150, 300, "Hello, GraphicsWindow!"))
            {
                TextWindow.WriteLine("Text drawn at (150, 300): Hello, GraphicsWindow!");
            }
            else
            {
                TextWindow.WriteLine($"Failed to draw text: {GraphicsWindow.LastError}");
            }

            // Clear the window after a key press
            TextWindow.WriteLine("Press any key to clear the window...");
            TextWindow.ReadKey();
            if (GraphicsWindow.Clear())
            {
                TextWindow.WriteLine("Graphics window cleared.");
            }
            else
            {
                TextWindow.WriteLine($"Failed to clear window: {GraphicsWindow.LastError}");
            }

            // Keep the window open
            TextWindow.WriteLine("Sleeping 5 seconds to close the graphics window.");
            Program.Sleep(5);
            Program.End();
        }
    }
}
```

# Result:

Works, cant be pasted here.

[Top](#code)