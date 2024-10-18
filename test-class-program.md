# Code:

```csharp
/*
 * Test program for class Program.
 */

using System;
using System.Security.Policy;

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            int args = Program.ArgumentCount();
            int prgDelay = 5;
            TextWindow.WriteLine("Program fired up with " + args + " arguments.");

            if (args > 0)
            {
                TextWindow.WriteLine("And the last argument is: " + Program.GetArgument(args));
            }
            else
            {
                TextWindow.WriteLine("Hard to show any arguments, since there is none.");
            }

            TextWindow.WriteLine("Program directory is " + Program.Directory);

            TextWindow.WriteLine("Next, i will delay the program for a " + prgDelay + " seconds and you cant interrupt.");
            Program.Delay(prgDelay * 1000);

            TextWindow.WriteLine("Program LastError should be null: " + Program.LastError);

            TextWindow.WriteLine("Now the program will Sleep for a " + prgDelay + " seconds and you can interrupt by pressing a key...");
            Program.Sleep(prgDelay);

            TextWindow.WriteLine("This you can see, but not the next since Program.End() at next line will close this program.");
            Program.End();
            TextWindow.WriteLine("You cant see this line because Program.End() in previous line.");
 
        }
    }
}
```

# Result:

With no args.
```text
// .\SBOE_Tests.exe
Program fired up with 0 arguments.
Hard to show any arguments, since there is none.
Program directory is C:\Users\ekvir\source\repos\SBOE_Tests\bin\Debug\net8.0-windows8.0\
Next, i will delay the program for a 5 seconds and you cant interrupt.
Program LastError should be null:
Now the program will Sleep for a 5 seconds and you can interrupt by pressing a key...
This you can see, but not the next since Program.End() at next line will close this program.
```

With some args.
```text
// .\SBOE_Tests.exe arg1 arg2 arg3
Program fired up with 3 arguments.
And the last argument is: arg3
Program directory is C:\Users\ekvir\source\repos\SBOE_Tests\bin\Debug\net8.0-windows8.0\
Next, i will delay the program for a 5 seconds and you cant interrupt.
Program LastError should be null:
Now the program will Sleep for a 5 seconds and you can interrupt by pressing a key...
This you can see, but not the next since Program.End() at next line will close this program.
```

[Top](#code)