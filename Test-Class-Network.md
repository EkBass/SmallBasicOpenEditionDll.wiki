# Code:

```csharp
/*
 * Test program for class Network.
 */

using System;
using System.Security.Policy;

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Awfully familiar links here :)
            const string daUrl = "https://raw.githubusercontent.com/EkBass/SmallBasicOpenEditionDll/refs/heads/master/Classes/Class_Network.cs";
            const string daFile = "https://github.com/EkBass/SmallBasicOpenEditionDll/blob/master/Classes/Class_Network.cs";

            /*
             * Here i make strings as nullable because i like to
            */

            // Downloads class Network from github.
            string? downloadedFile = Network.DownloadFile("Class_Network.cs", daFile);

            // Reads contents of the document of Class Network.
            string? downloadedContents = Network.GetWebPageContents(daUrl);

            // Let's see the LastError just in case.
            TextWindow.WriteLine("Network.LastError is: " + Network.LastError);

           TextWindow.WriteLine("Contents of web page are:\n\n" + downloadedContents);
           TextWindow.WriteLine("\n\nDownloaded file is at: " + downloadedFile);
        }
    }
}
```

# Result:

Output way too long to post here, but it did work as expected.

[Top](#code)