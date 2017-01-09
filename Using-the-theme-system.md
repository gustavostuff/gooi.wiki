GÖÖi uses a style object which accepts the following properties:
```lua
style = {
	font = gr.newFont("ProggySquare.ttf", 16),
	fgColor = "#FFFFFF",
	bgColor = "#FF8800F0",-- Orange with transparency
	mode3d = true,
	glass = true,
	radius = 3,
	innerRadius = 3
}
gooi.setStyle(style)-- Applies the style
```

Important notes:

* Set the style before creating any element
* For styling of an individual component see [Generic component](https://github.com/tavuntu/gooi/wiki/Using-components#generic-component)

