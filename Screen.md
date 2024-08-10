Screens are the containers for your UI elements. They can be enabled and disabled whenever, and the rendering order can be changed with the `ZIndex` property.

# Creation

To create a Screen, call `yan:Screen()`. This will return a Screen instance.

# Properties

**Enabled** : boolean
Determines whether or not to draw the Screen.

**ZIndex** : number
The rendering order of the screen when all screens are drawn with `yan:Draw()`

# Example

```lua

local MainMenu = yan:Screen()
local Popups = yan:Screen()

Popups.ZIndex = 2 -- Popups will draw above MainMenu.
```