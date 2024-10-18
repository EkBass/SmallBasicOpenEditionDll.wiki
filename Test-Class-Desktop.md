# Code:

```csharp
/*
 * Test program for class Desktop.
 * 
 * Beside of 'using SmallBasicOpenEditionDll' it would be possible to do it like:
 * 
 * [code]
 * namespace SmallBasicOpenEditionDll;
 * Program.Sleep(1)
 * ...
 * [/code] 
 */

using SmallBasicOpenEditionDll;

class TestProgram
{
    static void Main()
    {
        TextWindow.WriteLine("Desktop.Width: " + Desktop.Width);
        TextWindow.WriteLine("Desktop.Height: " + Desktop.Height);

        if (Desktop.SetWallpaper("C:\\Users\\ekvir\\Downloads\\newBackground.jpg"))
        {
            TextWindow.WriteLine("Background image changed succesfully.");
        }
        else
        {
            TextWindow.WriteLine(Desktop.LastError);
        }
        TextWindow.WriteLine("LastError should be null: " + Desktop.LastError);
        TextWindow.WriteLine("Test ended. Have a good day.");
    }
}
```
# Result:

```text
Desktop.Width: 2048
Desktop.Height: 1080
Background image changed succesfully.
LastError should be null:
Test ended. Have a good day.
```

[Top](#code)