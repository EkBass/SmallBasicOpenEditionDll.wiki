# Code:

```csharp
/*
 * Test program for class Timer.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Attach event handler to the Timer.Tick event
            Timer.Tick += OnTimerTick;

            // Set the interval to 1000 milliseconds (1 second)
            Timer.Interval = 1000;
            TextWindow.WriteLine($"Timer interval set to: {Timer.Interval} ms");

            // Start the timer
            TextWindow.WriteLine("Starting the timer...");
            Timer.Resume();

            // Wait for 5 seconds to allow the timer to tick
            Program.Sleep(5);

            // Pause the timer
            TextWindow.WriteLine("Pausing the timer...");
            Timer.Pause();
            TextWindow.WriteLine($"Is timer running: {Timer.IsRunning()}");

            // Resume the timer
            TextWindow.WriteLine("Resuming the timer...");
            Timer.Resume();
            TextWindow.WriteLine($"Is timer running: {Timer.IsRunning()}");

            // Stop the timer completely after 3 seconds
            Program.Delay(3000);
            TextWindow.WriteLine("Stopping the timer...");
            Timer.Stop();
            TextWindow.WriteLine($"Is timer running: {Timer.IsRunning()}");

            // Execute the timer once with a 2-second delay
            TextWindow.WriteLine("Executing the timer once with a 2-second delay...");
            Timer.ExecuteOnce(2000);

            // Wait for the one-time execution
            Thread.Sleep(3000);

            // Check for errors (if any)
            if (Timer.LastError != null)
            {
                TextWindow.WriteLine($"Error: {Timer.LastError}");
            }
        }

        // Timer event handler for the Tick event
        private static void OnTimerTick()
        {
            TextWindow.WriteLine($"Timer ticked at {DateTime.Now}");
        }
    }
}
```

# Result:

```text
Timer interval set to: 1000 ms
Starting the timer...
Timer ticked at 19.10.2024 16.20.37
Timer ticked at 19.10.2024 16.20.38
Timer ticked at 19.10.2024 16.20.39
Timer ticked at 19.10.2024 16.20.40
Timer ticked at 19.10.2024 16.20.41
Pausing the timer...
Is timer running: False
Resuming the timer...
Is timer running: True
Timer ticked at 19.10.2024 16.20.43
Timer ticked at 19.10.2024 16.20.44
Stopping the timer...
Timer ticked at 19.10.2024 16.20.45
Is timer running: False
Executing the timer once with a 2-second delay...
Timer ticked at 19.10.2024 16.20.47
```

[Top](#code)