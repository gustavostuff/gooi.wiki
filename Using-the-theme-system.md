GÖÖi uses a style object with some attributes, here's the default one (in component.lua):
```lua
component.style = {
    bgColor = component.colors.blue,
    fgColor = component.colors.white, -- Foreground color
    tooltipFont = love.graphics.newFont(love.window.toPixels(11)), -- tooltips are smaller than the main font
    radius = love.window.toPixels(3), -- radius for the outer shapes of components
    innerRadius = love.window.toPixels(3), -- For the inner ones
    showBorder = true, -- border for components
    borderColor = component.colors.blue,
    borderWidth = love.window.toPixels(2), -- in pixels
    borderStyle = "smooth", -- or "smooth"
    font = love.graphics.newFont(love.window.toPixels(13)),
}
```
use:
```lua
gooi.setStyle(style)
```
to apply a style following the conventions above, all the attributes are optional.

Important notes:

* Set the style before creating any element
* For styling of an individual component see [Generic component](https://github.com/tavuntu/gooi/wiki/Using-components#generic-component)

