* [Label](#label)
* [Button](#button)
* [Slider](#slider)


#Label
### Builder:
```lua
gooi.newLabel([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newLabel()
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
* setText(string|number) -- it uses tostring() internally
* setAlign(string) -- "left", "center" or "right"
* setIcon(string|[Image](https://love2d.org/wiki/Image)) -- the string is the path to image

#Button
### Builder:
```lua
gooi.newButton([table|string[,number,number[,number,number]]])
```
```lua
-- Examples:
gooi.newButton()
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
gooi.newCheck()-- Default value = 0.5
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
gooi.newRadio()-- Default value = 0.5
gooi.newRadio("radio")gooi.newRadio("radio", "civil-status", 4, 8)
gooi.newRadio("radio", "civil-status", 4, 8)
gooi.newRadio("radio", "civil-status", 4, 8, 100, 25)
gooi.newRadio({
    text = "radio",
    radioGroup = "civil-status" -- similar to radio name attribute in HTML
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    group = "grp1",
})
```
### Functions:
* setRadioGroup(string) -- prefereably diferent to any GUI group