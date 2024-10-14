'''csharp
// Create an alias for the SmallBasicOpenEditionDll namespace
using SB = SmallBasicOpenEditionDll;

static class SB_Program
{
    static void Main()
    {
        SB.TextWindow.WriteLine(SB.Clock.Time);
        SB.TextWindow.WriteLine(SB.Clock.Date);
        SB.TextWindow.WriteLine(SB.Clock.Time);
        SB.TextWindow.WriteLine(SB.Clock.Year);
        SB.TextWindow.WriteLine(SB.Clock.Month);
        SB.TextWindow.WriteLine(SB.Clock.Day);
        SB.TextWindow.WriteLine(SB.Clock.WeekDay);
        SB.TextWindow.WriteLine(SB.Clock.Hour);
        SB.TextWindow.WriteLine(SB.Clock.Minute);
        SB.TextWindow.WriteLine(SB.Clock.Second);
        SB.TextWindow.WriteLine(SB.Clock.Millisecond);
        SB.TextWindow.WriteLine(SB.Clock.ElapsedMilliseconds);
    }
}
'''