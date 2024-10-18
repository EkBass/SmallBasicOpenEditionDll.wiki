# Code

```csharp
/*
 * Test program for class Clock.
 * krisu.virtanen@gmail.com 2
 * Beside of 'using SmallBasicOpenEditionDll' it would be possible to do it like:
 * 
 * [code]
 * namespace SmallBasicOpenEditionDll
 * Program.Sleep(1)
 * ...
 * [/code] 
 */

using SmallBasicOpenEditionDll;

class TestProgram
{
    static void Main()
    {
        TextWindow.WriteLine("Current time: " + Clock.Time);
        TextWindow.WriteLine("Current date: " + Clock.Date);
        TextWindow.WriteLine("Current year: " + Clock.Year);
        TextWindow.WriteLine("Current month: " + Clock.Month);
        TextWindow.WriteLine("Current day: " + Clock.Day);
        TextWindow.WriteLine("Current weekday: " + Clock.WeekDay);
        TextWindow.WriteLine("Current hour: " + Clock.Hour);
        TextWindow.WriteLine("Current minute: " + Clock.Minute);
        TextWindow.WriteLine("Current second: " + Clock.Second);
        TextWindow.WriteLine("Current millisecond: " + Clock.Millisecond);
        TextWindow.WriteLine("Milliseconds passed since 2024: " + Clock.ElapsedMilliseconds);
        TextWindow.WriteLine("LastErros should be null: " + Clock.LastError);
        TextWindow.WriteLine("Milliseconds since program started: " + Clock.ElapsedMillisecondsAfterStart);
        TextWindow.WriteLine("LastError should be null: " + Clock.LastError);
        TextWindow.WriteLine("Test ended. Have a good day.");
    }
}
```

# Result:

```text
Current time: 13.01.41
Current date: 2024-10-18
Current year: 2024
Current month: 10
Current day: 18
Current weekday: Friday
Current hour: 13
Current minute: 1
Current second: 41
Current millisecond: 529
Milliseconds passed since 2024: System.Func`1[System.Int64]
LastErros should be null:
Milliseconds since program started: System.Func`1[System.Int64]
LastError should be null:
Test ended. Have a good day.
```

[Top](#code)