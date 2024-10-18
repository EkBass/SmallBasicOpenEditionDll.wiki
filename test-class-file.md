```csharp
/*
 * Test program for class File
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            string testFilePath = "testfile.txt";
            string testFilePathCopy = "testfile_copy.txt";
            string testDirectoryPath = "testdir";
            string testSubDirectoryPath = "testdir/subdir";

            // Testing File.WriteContents
            bool writeResult = File.WriteContents(testFilePath, "This is a test file.\nIt has multiple lines.");
            Console.WriteLine($"Write file: {writeResult}, Error: {File.LastError}");

            // Testing File.ReadContents
            string fileContents = File.ReadContents(testFilePath);
            Console.WriteLine($"Read contents:\n{fileContents}, Error: {File.LastError}");

            // Testing File.ReadLine
            string firstLine = File.ReadLine(testFilePath, 1);
            Console.WriteLine($"Read first line: {firstLine}, Error: {File.LastError}");

            // Testing File.WriteLine
            bool writeLineResult = File.WriteLine(testFilePath, 2, "This line is overwritten.");
            Console.WriteLine($"Write line: {writeLineResult}, Error: {File.LastError}");

            // Testing File.InsertLine
            bool insertLineResult = File.InsertLine(testFilePath, 2, "This is an inserted line.");
            Console.WriteLine($"Insert line: {insertLineResult}, Error: {File.LastError}");

            // Testing File.AppendContents
            bool appendResult = File.AppendContents(testFilePath, "\nThis is appended content.");
            Console.WriteLine($"Append contents: {appendResult}, Error: {File.LastError}");

            // Testing File.CopyFile
            bool copyFileResult = File.CopyFile(testFilePath, testFilePathCopy);
            Console.WriteLine($"Copy file: {copyFileResult}, Error: {File.LastError}");

            // Testing File.GetFiles
            string filesInDirectory = File.GetFiles("c:\\");
            Console.WriteLine($"Files in directory:\n{filesInDirectory}, Error: {File.LastError}");

            // Testing File.DeleteFile
            bool deleteFileResult = File.DeleteFile(testFilePathCopy);
            Console.WriteLine($"Delete file: {deleteFileResult}, Error: {File.LastError}");

            // Testing File.CreateDirectory
            bool createDirectoryResult = File.CreateDirectory(testDirectoryPath);
            Console.WriteLine($"Create directory: {createDirectoryResult}, Error: {File.LastError}");

            // Testing File.GetDirectories
            bool createSubDirResult = File.CreateDirectory(testSubDirectoryPath); // Create subdir for testing GetDirectories
            string directoriesInDirectory = File.GetDirectories(testDirectoryPath);
            Console.WriteLine($"Directories in directory:\n{directoriesInDirectory}, Error: {File.LastError}");

            // Testing File.DeleteDirectory
            bool deleteDirectoryResult = File.DeleteDirectory(testDirectoryPath);
            Console.WriteLine($"Delete directory: {deleteDirectoryResult}, Error: {File.LastError}");
        }
    }
}
```

```batch
Write file: True, Error: 2024-10-18 11.03.55:
Read contents:
This is a test file.
It has multiple lines., Error: 2024-10-18 11.03.55:
Read first line: This is a test file., Error: 2024-10-18 11.03.55:
Write line: True, Error: 2024-10-18 11.03.55:
Insert line: True, Error: 2024-10-18 11.03.55:
Append contents: True, Error: 2024-10-18 11.03.55:
Copy file: True, Error: 2024-10-18 11.03.55:
Files in directory:
c:\.GamingRoot
c:\appverifUI.dll
c:\DumpStack.log.tmp
c:\hiberfil.sys
c:\pagefile.sys
c:\Setup.log
c:\swapfile.sys
c:\vfcompat.dll, Error: 2024-10-18 11.03.55:
Delete file: True, Error: 2024-10-18 11.03.55:
Create directory: True, Error: 2024-10-18 11.03.55:
Directories in directory:
testdir\subdir, Error: 2024-10-18 11.03.55:
Delete directory: True, Error: 2024-10-18 11.03.55:
```