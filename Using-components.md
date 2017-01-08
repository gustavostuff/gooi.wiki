* [Label](#label)
* [Button](#button)
* [Slider](#slider)


#Label
### Builder:
```lua
-- gooi.newLabel([table|string[,number,number[,number,number]]])
gooi.newLabel()-- Default text = ""
gooi.newLabel("text")
gooi.newLabel("text", 4, 8)
gooi.newLabel("text", 4, 8, 100, 25)
gooi.newLabel({
    text = "text",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    align = "left",
    icon = "images/icon.png"
})
```
### Functions:
```lua
:setText(text)-- any object, it uses tostring() internally
:setAlign(align)-- string, "left", "center" or "right"
:setIcon(icon)-- string or [Image](https://love2d.org/wiki/Image) object
```

#Button
### Builder:
```lua
-- gooi.newButton([table|string[,number,number[,number,number]]])
gooi.newButton()
gooi.newButton("text")
gooi.newButton("text", 4, 8)
gooi.newButton("text", 4, 8, 100, 25)
gooi.newLabel({
    text = "text",
    x = 4,
    y = 8,
    w = 100,
    h = 25,
    align = "left",
    icon = "images/icon.png"
})
```
### Functions:
```lua
:setText(text)-- any object, it uses tostring() internally
:setAlign(align)-- string, "left", "center" or "right"
:setIcon(icon)-- string or [Image](https://love2d.org/wiki/Image) object
```

#Slider