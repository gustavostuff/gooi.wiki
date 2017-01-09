* [Label](#label)
* [Button](#button)
* [Slider](#slider)
* [Check Box](#check-box)
* [Radio Button](#radio-button)
* [Text Field](#text-field)
* [Progress Bar](#progress-bar)


#Label
### Builder:
```lua
gooi.newLabel([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newLabel("label")
gooi.newLabel("label", 4, 8)
gooi.newLabel("label", 4, 8, 100, 25)
gooi.newLabel({
    text = "label",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    align = "left", -- text alignment
    icon = "images/icon.png",
    group = "grp1"
})
```
### Functions:
* setText(string|number) ➤ It uses tostring() internally
* setAlign(string)       ➤ "left", "center" or "right"
* setIcon(string|[Image](https://love2d.org/wiki/Image)) ➤ The string is the path to image

#Button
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
* setText(string|number) -- it uses tostring() internally
* setAlign(string) -- "left", "center" or "right"
* setIcon(string|[Image](https://love2d.org/wiki/Image)) -- the string is the path to image

#Slider
###Builder:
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
* vertical() -- changes horizontal to vertical mode
* setValue(number) -- a number between 0 and 1
* getValue() -- returns the value with 2 decimals like 2.37

#Check Box
###Builder:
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
* change() -- toogles checked state

#Radio Button
###Builder:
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
* setRadioGroup(string) -- prefereably diferent to any GUI group
* select() -- selects this radio

#Text Field
###Builder:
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
* getText() -- returns the current text
* setText(string) -- sets the text

#Progress Bar
### Builder:
```lua
gooi.newBar([table|value[,number,number[,number,number]]])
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
* changeValue(number[,delta]) -- number must be between 0 and 1, use delta for a gradual change
* decreaseAt(number) -- number = amount per second, it automatically changes value over time
* increaseAt(number) -- same as decreaseAt(), in the other direction
* setWidth(w) -- sets the width of the component