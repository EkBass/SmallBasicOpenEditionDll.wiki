# Code:

```csharp
/*
 * Test program for class TextWindow.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Lets clear all first.
            TextWindow.Clear();

            // Set and Get TextWindow Title
            TextWindow.Title = "Test Console Window";
            Console.WriteLine($"Current Title: {TextWindow.Title}");

            // Change Foreground and Background Colors
            TextWindow.ForegroundColor = ConsoleColor.Cyan;
            TextWindow.BackgroundColor = ConsoleColor.Black;

            // Write data to TextWindow
            TextWindow.WriteLine("Hello, this is a test of the TextWindow class.");
            TextWindow.Write("This is written without a new line. ");
            TextWindow.WriteLine("Now we are back with a new line.");

            // Move the cursor
            TextWindow.CursorLeft = 10;
            TextWindow.CursorTop = 5;
            TextWindow.WriteLine("Cursor moved to (10, 5)");

            // Read from TextWindow
            TextWindow.WriteLine("Please enter a line of text:");
            string inputText = TextWindow.Read();
            TextWindow.WriteLine($"You entered: {inputText}");

            // Read a single key press
            TextWindow.WriteLine("Press any key to see its value:");
            char key = TextWindow.ReadKey();
            TextWindow.WriteLine($"You pressed: {key}");

            // Read a number from TextWindow
            TextWindow.WriteLine("Please enter a number:");
            dynamic number = TextWindow.ReadNumber();
            if (number != null)
            {
                TextWindow.WriteLine($"You entered the number: {number}");
            }
            else
            {
                TextWindow.WriteLine($"Error: {TextWindow.LastError}");
            }

            // Verify Access to TextWindow
            bool hasAccess = TextWindow.VerifyAccess();
            TextWindow.WriteLine($"TextWindow access verified: {hasAccess}");

            // Clear the TextWindow
            TextWindow.WriteLine("The TextWindow will clear after this message.");
            TextWindow.Pause();
            TextWindow.Clear();

            // Hide and Show TextWindow
            TextWindow.WriteLine("Now hiding the TextWindow...");
            TextWindow.Hide();
            Program.Sleep(2);
            TextWindow.WriteLine("Now showing the TextWindow again...");
            TextWindow.Show();

            // Pause if window is visible
            TextWindow.PauseIfVisible();
        }
    }
}
```

# Result:

Output not ideal to paste here, but it works.

[Top](#code)