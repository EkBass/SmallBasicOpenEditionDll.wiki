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

        if(Desktop.SetWallpaper(PATH_OR ULR_TO_IMAGE))
        {
            TextWindow.WriteLine("Background image changed succesfully.");
        
        }
        else
        {
            TextWindow.WriteLine(Desktop.LastError);
        }

        TextWindow.WriteLine("Test ended. Have a good day.");
    }
}
```

```batch
Desktop.Width: 2048
Desktop.Height: 1080
Background image changed succesfully.
Test ended. Have a good day.
```