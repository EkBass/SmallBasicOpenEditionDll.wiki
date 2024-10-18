# Code:

```csharp
/*
 * Test program for class Mouse
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Display the current mouse position
            int mouseX = Mouse.MouseX;
            int mouseY = Mouse.MouseY;
            TextWindow.WriteLine($"Current Mouse Position: X = {mouseX}, Y = {mouseY}");

            // Set a new mouse position (this operation may require system-level permission)
            Mouse.MouseX = 200;
            Mouse.MouseY = 150;
            TextWindow.WriteLine("Mouse position set to X = 200, Y = 150");

            // Display the new mouse position
            mouseX = Mouse.MouseX;
            mouseY = Mouse.MouseY;
            TextWindow.WriteLine($"New Mouse Position: X = {mouseX}, Y = {mouseY}");

            // Check if left mouse button is down
            bool isLeftButtonDown = Mouse.IsLeftButtonDown;
            TextWindow.WriteLine($"Is Left Button Down: {isLeftButtonDown}");

            // Check if right mouse button is down
            bool isRightButtonDown = Mouse.IsRightButtonDown;
            TextWindow.WriteLine($"Is Right Button Down: {isRightButtonDown}");

            // Hide the mouse cursor
            TextWindow.WriteLine("Hiding mouse cursor...");
            Mouse.HideCursor();
            TextWindow.WriteLine("Mouse cursor is now hidden.");

            // Simulate some delay for testing
            Program.Sleep(3);

            // Show the mouse cursor again
            TextWindow.WriteLine("Showing mouse cursor...");
            Mouse.ShowCursor();
            TextWindow.WriteLine("Mouse cursor is now visible.");
        }
    }
}
```

# Result:

```text
Current Mouse Position: X = 959, Y = 475
Mouse position set to X = 200, Y = 150
New Mouse Position: X = 200, Y = 150
Is Left Button Down: False
Is Right Button Down: False
Hiding mouse cursor...
Mouse cursor is now hidden.
Showing mouse cursor...
Mouse cursor is now visible.
```

[Top](#code)