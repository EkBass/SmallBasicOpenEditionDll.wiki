# Code:

```csharp
/*
 * Test program for class Stack.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {

            const string myStack = "myStack";

            Stack.PushValue(myStack, "First value");
            Stack.PushValue(myStack, "Second value");
            Stack.PushValue(myStack, "Third value value");
            Stack.PushValue(myStack, "Fourth value");

            while(Stack.GetCount(myStack) > 0)
            {
                TextWindow.WriteLine(Stack.PopValue(myStack));
            }

            TextWindow.WriteLine("LastError should be null: " + Stack.LastError);                
        }
    }
}
```

# Result:

```text
Fourth value
Third value value
Second value
First value
LastError should be null:
```

[Top](#code)