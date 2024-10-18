# Code:

```csharp
/*
 * Test program for class ImageList
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            string testImagePath = "PATH_TO_IMAGE1"; // Assume local path or URL for testing
            string testImagePath2 = "PATH_TO_IMAGE2"; // Another image for testing

            // Testing ImageList.LoadImage
            string imageName1 = ImageList.LoadImage(testImagePath);
            TextWindow.WriteLine($"Load image 1: {imageName1}, Error: {ImageList.LastError}");

            string imageName2 = ImageList.LoadImage(testImagePath2);
            TextWindow.WriteLine($"Load image 2: {imageName2}, Error: {ImageList.LastError}");

            // Testing ImageList.GetWidthOfImage
            int imageWidth1 = ImageList.GetWidthOfImage(imageName1);
            TextWindow.WriteLine($"Width of {imageName1}: {imageWidth1} px, Error: {ImageList.LastError}");

            int imageWidth2 = ImageList.GetWidthOfImage(imageName2);
            TextWindow.WriteLine($"Width of {imageName2}: {imageWidth2} px, Error: {ImageList.LastError}");

            // Testing ImageList.GetHeightOfImage
            int imageHeight1 = ImageList.GetHeightOfImage(imageName1);
            TextWindow.WriteLine($"Height of {imageName1}: {imageHeight1} px, Error: {ImageList.LastError}");

            int imageHeight2 = ImageList.GetHeightOfImage(imageName2);
            TextWindow.WriteLine($"Height of {imageName2}: {imageHeight2} px, Error: {ImageList.LastError}");

            // Testing ImageList.GetImageByName
            var imageObject1 = ImageList.GetImageByName(imageName1);
            if (imageObject1 != null)
            {
                TextWindow.WriteLine($"Successfully retrieved image object for {imageName1}, Error: {ImageList.LastError}");
            }
            else
            {
                TextWindow.WriteLine($"Failed to retrieve image object for {imageName1}, Error: {ImageList.LastError}");
            }

            var imageObject2 = ImageList.GetImageByName(imageName2);
            if (imageObject2 != null)
            {
                TextWindow.WriteLine($"Successfully retrieved image object for {imageName2}, Error: {ImageList.LastError}");
            }
            else
            {
                TextWindow.WriteLine($"Failed to retrieve image object for {imageName2}, Error: {ImageList.LastError}");
            }
        }
    }
}
```

# Result:

```text
Load image 1: Image0, Error:
Load image 2: Image1, Error:
Width of Image0: 1280 px, Error:
Width of Image1: 2000 px, Error:
Height of Image0: 767 px, Error:
Height of Image1: 1333 px, Error:
Successfully retrieved image object for Image0, Error:
Successfully retrieved image object for Image1, Error:
```

[Top](#code)