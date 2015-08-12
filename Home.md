
# Getting started


GOOi ("Good-sized Optional Open Interface") is a simple Android-oriented LÖVE library which helps you to create _cute_ GUI's, it has events support (pressing, releasing and movement events). GOOi works in desktop computers as well, it currently features.

* Labels
* Buttons
* Sliders
* Check boxes
* Radio buttons
* Text fields
* Progess bars
* Spinners
* Joysticks
* Tooltips

### Examples

With this code you get a nice button which actually does something:

`
require "gooi"
function love.load()
	gooi.newButton("btn_1", "The button"):onPress(function() love.graphics.setBackgroundColor(0, 127, 0) end)
end
function love.draw()
	gooi.draw()
end
function love.mousepressed(button, x, y) gooi.pressed() end
function love.mousereleased(button, x, y) gooi.released() end
`

In the code above we're creating a button with the minimum required parameters, and ID and a label, bounds and other properties will be set by default. Just after creating the button we set its _press_ event, sending a function.

`
gooi.newButton("btn_nice", "A nice button!", 100, 150, 200, 40, "image.png", "niceButtonsGroup")
`

The above _builder_ will generate a button with the given bounds (x, y, w, and h), and image to the left of the label and it will be clasified in the "niceButtonsGroup" group, which means you'll need to draw it with `gooi.draw("niceButtonsGroup")` because ``gooi.draw()` will only draw the components in the "default" group (when you don't specify this parameter).

GOOi is still in development and if you find any issue (you will) please feel free to report it.

IMPORTANT: I'm currently writing this wiki but not all the source in the repository is updated, I'll commit the last changes ASAP, thanks!