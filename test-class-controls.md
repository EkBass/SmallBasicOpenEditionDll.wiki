# Code:

```csharp
/*
 * Test program for class Controls.
 */

namespace SmallBasicOpenEditionDll
{

    class TestProgram
    {
        static void Main()
        {
            // Initialize the GraphicsWindow
            GraphicsWindow.Width = 600;
            GraphicsWindow.Height = 400;
            GraphicsWindow.BackgroundColor = "LightGray";
            GraphicsWindow.Show();

            // Add a Button
            string button1 = Controls.AddButton("Click Me", 50, 50);
            string button2 = Controls.AddButton("Move Me", 50, 100);

            // Add a single-line TextBox
            string textBox1 = Controls.AddTextBox(50, 150);

            // Add a multi-line TextBox with default size
            string multiLineTextBox1 = Controls.AddMultiLineTextBox(50, 200);

            // Add a multi-line TextBox with custom size
            string multiLineTextBox2 = Controls.AddMultiLineTextBoxWithSize(250, 50, 200, 100);

            // Set up event handling for button clicks
            Controls.ButtonClicked += (sender, e) =>
            {
                // Check if button1 is clicked
                if (Controls.LastClickedButton == button1)
                {
                    Console.WriteLine($"Button '{button1}' clicked!");

                    // Set text in the single-line text box
                    Controls.SetTextBoxText(textBox1, "Button Clicked!");
                }

                // Move button2 when it is clicked
                if (Controls.LastClickedButton == button2)
                {
                    Controls.Move(button2, 200, 100);
                    Console.WriteLine($"Button '{button2}' moved to (200, 100)");
                }
            };

            // Set up event handling for textbox input
            Controls.TextTyped += (sender, e) =>
            {
                // Print the text in textBox1 whenever the user types in it
                if (Controls.LastTypedTextBox == textBox1)
                {
                    string text = Controls.GetTextBoxText(textBox1);
                    Console.WriteLine($"TextBox1 contains: {text}");
                }
            };

            // Resize multi-line text box2 after some interaction
            Controls.SetSize(multiLineTextBox2, 300, 150);
            Console.WriteLine($"Resized '{multiLineTextBox2}' to 300x150");

            // Demonstrate removing a control (remove button1 after 3 seconds)
            Program.Sleep(3);

            Application.Run(); // Keep the window open
        }
    }
}

```

[Top](#code)