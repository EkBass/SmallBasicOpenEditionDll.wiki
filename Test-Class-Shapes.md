# Code:

```csharp
/*
 * Test program for class Shapes.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Initialize and show the Graphics Window
            GraphicsWindow.Show();
            GraphicsWindow.Width = 600;
            GraphicsWindow.Height = 400;
            GraphicsWindow.BackgroundColor = "LightGray";

            string imgName = ImageList.LoadImage("C:\\Users\\ekvir\\Downloads\\asset.png");
            // Test AddRectangle
            string rectangleName = Shapes.AddRectangle(100, 60);
            if (rectangleName != null) Shapes.Move(rectangleName, 50, 50);  // Move rectangle to (50, 50)

            // Test AddEllipse
            string ellipseName = Shapes.AddEllipse(80, 120);
            if (ellipseName != null) Shapes.Move(ellipseName, 200, 100);  // Move ellipse to (200, 100)

            // Test AddTriangle
            string triangleName = Shapes.AddTriangle(100, 50, 150, 150, 50, 150);
            if (triangleName != null) Shapes.Move(triangleName, 300, 50);  // Move triangle to (300, 50)

            // Test AddLine
            string lineName = Shapes.AddLine(10, 10, 150, 150);
            if (lineName != null) Shapes.Move(lineName, 450, 50);  // Move line to (450, 50)

            // Test AddImage (ensure "TestImage.png" exists in your ImageList)
            string imageName = Shapes.AddImage(imgName);
            if (imageName != null) Shapes.Move(imageName, 50, 250);  // Move image to (50, 250)

            // Keep the window open until manually closed
            Application.Run();
        }
    }
}

```

# Result:

No possible to paste here, but works.

[Top](#code)

