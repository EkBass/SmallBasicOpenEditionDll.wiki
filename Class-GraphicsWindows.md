# Description:

The `GraphicsWindow` class provides functionality for creating, customizing, and managing a graphical window. You can control its properties, such as background color, dimensions, resizability, and draw shapes and text on it. The class also includes event handling for key and mouse actions within the graphics window.

## Properties

### `GraphicsWindow.Width`
- **Description:** Gets or sets the width of the graphics window in pixels.
- **Example:** `800`

### `GraphicsWindow.Height`
- **Description:** Gets or sets the height of the graphics window in pixels.
- **Example:** `600`

### `GraphicsWindow.BackgroundColor`
- **Description:** Gets or sets the background color of the graphics window. The color should be a valid color name.
- **Example:** `"White"`

### `GraphicsWindow.PenColor`
- **Description:** Gets or sets the pen color for drawing shapes. The color should be a valid color name.
- **Example:** `"Black"`

### `GraphicsWindow.BrushColor`
- **Description:** Gets or sets the brush color used for filling shapes. The color should be a valid color name.
- **Example:** `"Red"`

### `GraphicsWindow.PenWidth`
- **Description:** Gets or sets the width of the pen used for drawing shapes.
- **Example:** `2`

### `GraphicsWindow.FontName`
- **Description:** Gets or sets the name of the font used for drawing text.
- **Example:** `"Arial"`

### `GraphicsWindow.FontSize`
- **Description:** Gets or sets the size of the font used for drawing text.
- **Example:** `12`

### `GraphicsWindow.LastError`
- **Description:** Stores the last error message, if any operation fails, including a timestamp in `yyyy-MM-dd HH:mm:ss` format.
- **Example:** `"2024-10-16 14:30:00: Invalid pen color: InvalidColorName"`

## Events

### `GraphicsWindow.KeyDown`
- **Description:** Occurs when a key is pressed while the graphics window has focus.

### `GraphicsWindow.KeyUp`
- **Description:** Occurs when a key is released while the graphics window has focus.

### `GraphicsWindow.MouseDown`
- **Description:** Occurs when the mouse button is pressed down in the graphics window.

### `GraphicsWindow.MouseUp`
- **Description:** Occurs when the mouse button is released in the graphics window.

### `GraphicsWindow.MouseMove`
- **Description:** Occurs when the mouse is moved within the graphics window.

## Methods

### `GraphicsWindow.Show()`
- **Description:** Displays the graphics window and initializes it if it hasn't been created yet.
- **Returns:** `true` if successful, `false` if an error occurred.


[Top](#description)