```csharp
// WhileLoop.sb in C# using SmallBasicOpenEditionDll
namespace SmallBasicOpenEditionDll.Classes
{
    class TestProgram
    {
        public static int x = 100;
        static void Main()
        {
            while (x > 0)
            {
                TextWindow.WriteLine(x);
                x /= 2;
            }
        }
    }
}
```

```basic
' WhileLoop.sb
number = 100
While (number > 0)
  TextWindow.WriteLine(number)
  number = number / 2
EndWhile
```