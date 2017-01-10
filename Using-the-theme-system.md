GÖÖi uses a style object with some attributes, here's the default one:
```lua
style = {
	bgColor = {12, 183, 242, 170}, -- LOVE blue
	fgColor = {255, 255, 255, 255},
	tooltipFont = love.graphics.newFont(love.graphics.getWidth() / 70),
	radius = 3,
	innerRadius = 3,
	showBorder = false,
	borderColor = {12, 183, 242, 255},
	borderWidth = 2,
	font = love.graphics.newFont(love.graphics.getWidth() / 70),
	mode3d = false,
	glass = false
}
```
use:
```lua
gooi.setStyle(style)
```
to apply any style, all the attributes are optional.

Important notes:

* Set the style before creating any element
* For styling of an individual component see [Generic component](https://github.com/tavuntu/gooi/wiki/Using-components#generic-component)

