# Code:

```csharp
/*
 * Test program for class Queue.
 */

using System;
using System.Security.Policy;

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            const string myQue = "myQue";

            // Let's add some values to que.
            Queue.EnqueueValue(myQue, "First");
            Queue.EnqueueValue(myQue, "Second");
            Queue.EnqueueValue(myQue, "Third");
            Queue.EnqueueValue(myQue, "Fourth");

            // Count them
            TextWindow.WriteLine(myQue + " should now have a 4 values: " + Queue.GetCount(myQue));

            // Loop them out
            while(Queue.GetCount(myQue) > 0)
            {
                TextWindow.WriteLine("Value of current que is: " + Queue.DequeueValue(myQue));
            }

            TextWindow.WriteLine("Queue.LastError should be null: " + Queue.LastError);
        }
    }
}
```

# Result:

```text
myQue should now have a 4 values: 4
Value of current que is: First
Value of current que is: Second
Value of current que is: Third
Value of current que is: Fourth
Queue.LastError should be null:
```

[Top](#code)