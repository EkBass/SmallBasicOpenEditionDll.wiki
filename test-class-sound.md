# Code:

```csharp
/*
 * Test program for class Sound.
 */

using System;
using System.Security.Policy;

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        const string filePath = "C:\\Users\\ekvir\\Downloads\\mp3.mp3";
        static void Main()
        {
            TextWindow.WriteLine("Playing Click...");
            Sound.PlayClick();
            Program.Sleep(2);

            TextWindow.WriteLine("Playing ClickAndWait...");
            Sound.PlayClickAndWait();
            Program.Sleep(2);

            TextWindow.WriteLine("Playing Chime...");
            Sound.PlayChime();
            Program.Sleep(2);

            TextWindow.WriteLine("Playing ChimeAndWait...");
            Sound.PlayChimeAndWait();

            TextWindow.WriteLine("Playing Chimes...");
            Sound.PlayChimes();
            Program.Sleep(2);

            TextWindow.WriteLine("Playing ChimesAndWait...");
            Sound.PlayChimesAndWait();

            TextWindow.WriteLine("Playing BellRing...");
            Sound.PlayBellRing();
            Program.Sleep(2);

            TextWindow.WriteLine("Playing BellRingAndWait...");
            Sound.PlayBellRingAndWait();

            TextWindow.WriteLine("Playing: " + filePath + " for a few seconds and then pausing it.");
            Sound.Play(filePath);
            Program.Sleep(5);

            TextWindow.WriteLine("Pausing it now...");
            Sound.Pause();
            Program.Sleep(5);

            TextWindow.WriteLine("Lets continue now.");
            Sound.Continue();
            Program.Sleep(5);
            Sound.Stop();

            TextWindow.WriteLine("Playing it as PlayAndWait");
            Sound.PlayAndWait(filePath);

            TextWindow.WriteLine("LastError should be null: " + Sound.LastError);
        }
    }
}
```

# Result:

```text
// Result in audio was as expected.
Playing Click...
Playing ClickAndWait...
Playing Chime...
Playing ChimeAndWait...
Playing Chimes...
Playing ChimesAndWait...
Playing BellRing...
Playing BellRingAndWait...
Playing: C:\Users\ekvir\Downloads\mp3.mp3 for a few seconds and then pausing it.
Pausing it now...
Lets continue now.
Playing it as PlayAndWait
LastError should be null:
```

[Top](#code)