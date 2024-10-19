# Code:

```csharp
/*
 * Test program for class Text.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {

            string aString = "First text.";
            string bString = "Second text.";
            string cString = "Thirds text.";
            string dString = Text.Append(aString, bString);
            TextWindow.WriteLine("dString: " + dString);
            TextWindow.WriteLine("Lenght of dString: " + Text.GetLength(dString));
            TextWindow.WriteLine("aString should be SubText of dString: " + Text.IsSubText(dString, aString));
            TextWindow.WriteLine("bString should end the dString: " + Text.EndsWith(dString, bString));
            TextWindow.WriteLine("But dString does not start with bString: " + Text.StartsWith(dString, bString));
            TextWindow.WriteLine("With out 4 first characters of cString are: " + Text.GetSubTextToEnd(cString, 4));
            TextWindow.WriteLine("Thirds character and following 2 of cString are: " + Text.GetSubText(cString, 3, 3));
            TextWindow.WriteLine("First occurance of 'text' at dString is at: " + Text.GetIndexOf(dString, "text"));
            TextWindow.WriteLine("'AAA' converted with .ConverToLowerCase is: " + Text.ConvertToLowerCase("AAA"));
            TextWindow.WriteLine("'bbb' converted with .ConverToUpperCase is: " + Text.ConvertToUpperCase("bbb"));
            TextWindow.WriteLine("Character code '92' outputs as: " + Text.GetCharacter(92));
            TextWindow.WriteLine("And character of 'A' as code is: " + Text.GetCharacterCode("A"));
            TextWindow.WriteLine("Lets invert 'Foo Bar': " + Text.InvertText("Foo Bar"));
            TextWindow.WriteLine("A numerical value of 123 as string is: " + Text.Str(123));
            TextWindow.WriteLine("LastError should be null: " + Text.LastError);                
        }
    }
}
```

# Result:

```text
dString: First text.Second text.
Lenght of dString: 23
aString should be SubText of dString: True
bString should end the dString: True
But dString does not start with bString: False
With out 4 first characters of cString are: rds text.
Thirds character and following 2 of cString are: ird
First occurance of 'text' at dString is at: 7
'AAA' converted with .ConverToLowerCase is: aaa
'bbb' converted with .ConverToUpperCase is: BBB
Character code '92' outputs as: \
And character of 'A' as code is: 65
Lets invert 'Foo Bar': raB ooF
A numerical value of 123 as string is: 123
LastError should be null:
```

[Top](#description)