# Code:

```csharp
/*
 * Test program for class Math
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Testing Math.Pi
            double piValue = Math.Pi;
            TextWindow.WriteLine($"Pi value: {piValue}");

            // Testing Math.Abs
            double absValue = Math.Abs(-10.5);
            TextWindow.WriteLine($"Absolute value of -10.5: {absValue}, Error: {Math.LastError}");

            // Testing Math.Ceiling
            double ceilingValue = Math.Ceiling(5.4);
            TextWindow.WriteLine($"Ceiling of 5.4: {ceilingValue}, Error: {Math.LastError}");

            // Testing Math.Floor
            double floorValue = Math.Floor(5.9);
            TextWindow.WriteLine($"Floor of 5.9: {floorValue}, Error: {Math.LastError}");

            // Testing Math.NaturalLog
            double naturalLogValue = Math.NaturalLog(10);
            TextWindow.WriteLine($"Natural log of 10: {naturalLogValue}, Error: {Math.LastError}");

            // Testing Math.Log
            double logValue = Math.Log(100);
            TextWindow.WriteLine($"Base-10 log of 100: {logValue}, Error: {Math.LastError}");

            // Testing Trigonometric functions
            double cosineValue = Math.Cos(Math.GetRadians(60)); // Cosine of 60 degrees
            TextWindow.WriteLine($"Cosine of 60 degrees: {cosineValue}, Error: {Math.LastError}");

            double sineValue = Math.Sin(Math.GetRadians(30)); // Sine of 30 degrees
            TextWindow.WriteLine($"Sine of 30 degrees: {sineValue}, Error: {Math.LastError}");

            double tangentValue = Math.Tan(Math.GetRadians(45)); // Tangent of 45 degrees
            TextWindow.WriteLine($"Tangent of 45 degrees: {tangentValue}, Error: {Math.LastError}");

            // Testing Inverse Trigonometric functions
            double arcCosineValue = Math.ArcCos(0.5);
            TextWindow.WriteLine($"Arccosine of 0.5: {arcCosineValue} radians, Error: {Math.LastError}");

            double arcSineValue = Math.ArcSin(0.5);
            TextWindow.WriteLine($"Arcsine of 0.5: {arcSineValue} radians, Error: {Math.LastError}");

            double arcTangentValue = Math.ArcTan(1);
            TextWindow.WriteLine($"Arctangent of 1: {arcTangentValue} radians, Error: {Math.LastError}");

            // Testing Math.GetDegrees and Math.GetRadians
            double degreesValue = Math.GetDegrees(Math.Pi / 2);
            TextWindow.WriteLine($"Radians to degrees (Pi/2): {degreesValue}, Error: {Math.LastError}");

            double radiansValue = Math.GetRadians(90);
            TextWindow.WriteLine($"Degrees to radians (90 degrees): {radiansValue}, Error: {Math.LastError}");

            // Testing Math.SquareRoot
            double sqrtValue = Math.SquareRoot(16);
            TextWindow.WriteLine($"Square root of 16: {sqrtValue}, Error: {Math.LastError}");

            // Testing Math.Power
            double powerValue = Math.Power(2, 3);
            TextWindow.WriteLine($"2 raised to the power of 3: {powerValue}, Error: {Math.LastError}");

            // Testing Math.Round
            double roundedValue = Math.Round(5.67);
            TextWindow.WriteLine($"Round 5.67: {roundedValue}, Error: {Math.LastError}");

            // Testing Math.Max and Math.Min
            double maxValue = Math.Max(10, 20);
            TextWindow.WriteLine($"Max of 10 and 20: {maxValue}, Error: {Math.LastError}");

            double minValue = Math.Min(10, 20);
            TextWindow.WriteLine($"Min of 10 and 20: {minValue}, Error: {Math.LastError}");

            // Testing Math.Remainder
            double remainderValue = Math.Remainder(10, 3);
            TextWindow.WriteLine($"Remainder of 10 divided by 3: {remainderValue}, Error: {Math.LastError}");

            // Testing Math.GetRandomNumber
            int randomNumber = Math.GetRandomNumber(100);
            TextWindow.WriteLine($"Random number between 1 and 100: {randomNumber}, Error: {Math.LastError}");

            // Testing Math.GetRandomBoolean
            bool randomBoolean = Math.GetRandomBoolean();
            TextWindow.WriteLine($"Random boolean: {randomBoolean}, Error: {Math.LastError}");

            // Testing Math.GetRandomString
            string randomString = Math.GetRandomString(10);
            TextWindow.WriteLine($"Random string of length 10: {randomString}, Error: {Math.LastError}");

            // Testing Math.DoubleToDecimal
            decimal decimalValue = Math.DoubleToDecimal(123.456);
            TextWindow.WriteLine($"Decimal value of 123.456: {decimalValue}, Error: {Math.LastError}");

            // Lets make a error on purpose.
            randomNumber = Math.GetRandomNumber(-100);
            TextWindow.WriteLine("We should have a error message at 'LastError' now: " + Math.LastError);
        }
    }
}
```

# Result:

```text
Pi value: 3,141592653589793
Absolute value of -10.5: 10,5, Error:
Ceiling of 5.4: 6, Error:
Floor of 5.9: 5, Error:
Natural log of 10: 2,302585092994046, Error:
Base-10 log of 100: 2, Error:
Cosine of 60 degrees: 0,5000000000000001, Error:
Sine of 30 degrees: 0,49999999999999994, Error:
Tangent of 45 degrees: 0,9999999999999999, Error:
Arccosine of 0.5: 1,0471975511965979 radians, Error:
Arcsine of 0.5: 0,5235987755982989 radians, Error:
Arctangent of 1: 0,7853981633974483 radians, Error:
Radians to degrees (Pi/2): 90, Error:
Degrees to radians (90 degrees): 1,5707963267948966, Error:
Square root of 16: 4, Error:
2 raised to the power of 3: 8, Error:
Round 5.67: 6, Error:
Max of 10 and 20: 20, Error:
Min of 10 and 20: 10, Error:
Remainder of 10 divided by 3: 1, Error:
Random number between 1 and 100: 79, Error:
Random boolean: False, Error:
Random string of length 10: pA4)9!9A]v, Error:
Decimal value of 123.456: 123,456, Error:
We should have a error message at 'LastError' now: 2024-10-18 13.42.03: Invalid parameter: '-100' Parameter must be positive integer.
```

[Top](#code)