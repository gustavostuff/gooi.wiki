* [Label](#label)
* [Button](#button)
* [Slider](#slider)
* [Check Box](#check-box)
* [Radio Button](#radio-button)
* [Text Field](#text-field)
* [Progress Bar](#progress-bar)
* [Spinner](#spinner)
* [Joystick](#joystick)
* [Knob](#knob)
* [Panel](#panel)
* [Modal](#modal)
* [Tooltip](#tooltip)

Part of the API is applicable for any component, see this:
* [Generic Component](#generic-component)


# Label
### Builder:
```lua
gooi.newLabel([table|string[,number,number[,number,number]]])
```
### Examples
```lua
gooi.newLabel({
    text = "label",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    icon = "images/icon.png",
    group = "grp1" -- See details in "Using groups" section
})
gooi.newLabel("label") -- Removed in 0.0.4
gooi.newLabel("label", 4, 8) -- Removed in 0.0.4
gooi.newLabel("label", 4, 8, 100, 25) -- Removed in 0.0.4
```
### Functions:
* setText(string|number) ➤ It uses tostring() internally
* setAlign(string) ➤ "left", "center" or "right" **Removed in 0.0.4**
* setIcon(string|[Image](https://love2d.org/wiki/Image)) ➤ The string is the path to image

# Button
### Builder:
```lua
gooi.newButton([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newButton("button")
gooi.newButton("button", 4, 8)
gooi.newButton("button", 4, 8, 100, 25)
gooi.newButton({
    text = "button",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    align = "left",
    icon = "images/icon.png",
    group = "grp1"
})
```
### Functions:
* setText(string|number) ➤ It uses tostring() internally
* setAlign(string) ➤ "left", "center" or "right"
* setIcon(string|[Image](https://love2d.org/wiki/Image)) ➤ The string is the path to image

# Slider
### Builder:
```lua
gooi.newSlider([table|number[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newSlider()-- Default value = 0.5
gooi.newSlider(0.3)
gooi.newSlider(0.3, 4, 8)
gooi.newSlider(0.3, 4, 8, 100, 25)
gooi.newSlider({
    value = 0.3,
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1"
})
```
### Functions:
* vertical() ➤ Changes horizontal to vertical mode
* setValue(number) ➤ A number between 0 and 1
* getValue() ➤ Returns a number between 0 and 1, with format #.##

# Check Box
### Builder:
```lua
gooi.newCheck([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newCheck("checkbox")
gooi.newCheck("checkbox", 4, 8)
gooi.newCheck("checkbox", 4, 8, 100, 25)
gooi.newCheck({
    text = "checkbox",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1",
    checked = true -- default = false
})
```
### Functions:
* change() ➤ Toogle checked state

# Radio Button
### Builder:
```lua
gooi.newRadio([table|string,string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newRadio("radio", "civil-status")
gooi.newRadio("radio", "civil-status", 4, 8)
gooi.newRadio("radio", "civil-status", 4, 8, 100, 25)
gooi.newRadio({
    text = "radio",
    radioGroup = "civil-status" -- similar to radio name attribute in HTML
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    selected = true, -- default = false
    group = "grp1",
})
```
### Functions:
* setRadioGroup(string) ➤ Different to any GUI group, prefereably
* select() ➤ Selects this radio

# Text Field
### Builder:
```lua
gooi.newText([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newText("text")
gooi.newText("text", 4, 8)
gooi.newText("text", 4, 8, 100, 25)
gooi.newText({
    text = "radio",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1",
})
```
### Functions:
* getText() ➤ Returns the current text
* setText(string) ➤ Sets the text

# Progress Bar
### Builder:
```lua
gooi.newBar([table|number[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newBar(0.75) -- default value = 0.5
gooi.newBar(0.75, 4, 8)
gooi.newBar(0.75, 4, 8, 100, 25)
gooi.newBar({
    value = 0.75,
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1"
})
```
### Functions:
* changeValue(number[,delta]) ➤ Number between 0 and 1, use delta for a gradual change
* getValue() ➤ Returns a number between 0 and 1, with format #.##
* decreaseAt(number) ➤ Amount per second, it automatically changes value over time
* increaseAt(number) ➤ Same as decreaseAt(), in the other direction
* setWidth(w) ➤ Sets the width of the component

# Spinner
### Builder:
```lua
gooi.newSpinner([table|number,number,number[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newSpinner(-20, 20, 0) -- Min, max and current value
gooi.newSpinner(-20, 20, 0, 4, 8, 100, 25)
gooi.newSpinner({
    min = -20,
    max = 20,
    value = 0,
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1"
})
```
### Functions:
* plus() ➤ Adds 1 to the current value
* minus() ➤ Subtracts 1 to the current value
* getValue() ➤ Returns the current value

# Joystick
### Builder:
```lua
gooi.newJoy([table|number,number[number,number,[string|(LÖVE Image)]]])
```
```lua
-- Examples:
gooi.newJoy(100, 100)
gooi.newJoy(100, 100, 100 , 0.2) -- deadzone = 20%
gooi.newJoy(100, 100, 100 , 0.2, "path/to/image.png")
gooi.newJoy({
    x = 4,
    y = 8,
    size = 100, -- width and height
    deadZone = 0.2 -- deadzone = 20%
    image = "images/icon.png",
    group = "grp1"
})
```
### Functions:
* xValue() ➤ Return the horizontal value, a number between -1 and 1, with format #.##
* yValue() ➤ Return the vertical value, a number between -1 and 1, with format #.##
* setImage(string|[Image](https://love2d.org/wiki/Image)) ➤ Sets an image as the actual joystick
* noSpring() ➤ Using this, the joystick stays in the given position/direction
* noScaling() ➤ To not scale image set as stick
* anyPoint() ➤ To move stick even if the touch/click is not over it
* setDigital() ➤ Converts from analog to an 8 direction joystick, arcade style
* direction() ➤ Returns "l", "r", "t" "b", "bl", "br", "tl" or "tr" when digital

# Knob
### Builder:
```lua
gooi.newKnob([table|number[number,number,number]])
```
```lua
-- Examples:
gooi.newKnob(0.2)
gooi.newKnob(0.2, 4, 8, 100)
gooi.newKnob({
    value = 0.2 -- default = 0.5
    x = 4,
    y = 8,
    size = 100,-- width and height
    group = "grp1"
})
```
### Functions:
* getValue() ➤ Returns a number between 0 and 1, with format #.##
* setValue(number) ➤ A number between 0 and 1

# Panel
For this component see [Using panels](https://github.com/tavuntu/gooi/wiki/Using-panels) section

# Modal
Modals are little windows which you can't close until an action is selected, the possible actions are: "OK", "Cancel" and "Yes" (labels are parametrizable). GÖÖi has alert() and confirm() modals, the syntax in simple:
```lua
gooi.alert("This is a message!")
-- or:
gooi.alert("This is a message!", function()
    -- do something when OK
end)
```
Result:

[![ss8.png](https://s29.postimg.org/ba9knc91z/ss8.png)](https://postimg.org/image/eh446ythv/)
```lua
gooi.confirm("Are you sure?", function()
    -- do something if Yes
end)

-- or:

gooi.confirm("Are you sure?", function()
    -- do something if Yes
end, function()
    -- do something if Cancel
end)
```
Result:

[![ss9.png](https://s28.postimg.org/7htysl1bh/ss9.png)](https://postimg.org/image/vlkqgvjs9/)

Both confirm() and alert() can accept a table:

```lua
gooi.alert({
	msg = "This is an alert!",
	ok = function()
		gooi.alert("You pressed Yup")
	end,
	okText = "Yup"
})
```
```lua
gooi.confirm({
	msg = "Do you like GÖÖi?",
	ok = function()
		gooi.alert("Yay!")
	end,
	cancel = function()
		gooi.alert(":(")
	end,
	okText = "Yup",
	cancelText = "Nope"
})
```
# Tooltip
A tooltip is not a component itselft but an attribute, the usage is simple:
```lua
gooi.newButton("new button"):setTooltip("this is a tooltip")
```

# Generic component

Generic components are created implicitly when a button, a label or any other one is created (something similar to Heritage in Java or Python). This is the list of generic functions:
* setGroup(string) ➤ Defines the GUI group, see [Using groups](https://github.com/tavuntu/gooi/wiki/Using-groups) for details
* setVisible(boolean) ➤ To hide/show the current component and its children, if any
* setGroupVisible(string) ➤ Applies setVisible() to all the components of a given group
* setEnabled(boolean) ➤ To enable/disable the current component and its children, if any
* setGroupEnable(string) ➤ Applies setEnabled() to all the components of a given group
* getByGroup(string) ➤ Gets a list of elements matching the group like "menu_screen"
* getByGroupAndType(string, string) ➤ "select_character_screen" and "button", for instance
* setOpaque(boolean) ➤ Useful for labels, though they can look like buttons when opaque
* setBounds(string) ➤ Sets the bounds of the component, useful for the "free" ones (no layout)
* overIt([number,number]) ➤ Returns true if the mouse or touch is over the given component
* setStyle(object) ➤ An object with the style properties, see [Using the theme system](https://github.com/tavuntu/gooi/wiki/Using-the-theme-system) for details
* bg([string|table]) ➤ Changes the background, it can be a CSS string or an RGB table
* fg([string|table]) ➤ Same for the foreground (white by default)
* setRadius([number,[number]]) ➤ Outer and inner radius (in pixels)
* primary() ➤ bootstrap 4 style analog (default style)
* success() ➤ bootstrap 4 style analog
* info() ➤ bootstrap 4 style analog
* warning() ➤ bootstrap 4 style analog
* danger() ➤ bootstrap 4 style analog
* secondary() ➤ bootstrap 4 style analog
* inverted() ➤ bootstrap 4 style analog

**NOTE**: bg(string|table) shouldn't be used in love.update or love.draw, it can be slow, in the other hand, bg() with no parameters is safe to use anywhere